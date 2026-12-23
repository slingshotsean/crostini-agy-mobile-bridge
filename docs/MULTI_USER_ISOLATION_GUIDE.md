# Multi-User Isolation Setup Guide (Chromebook / Crostini + Termius + Tailscale)

Cleanly isolate **Antigravity CLI (`agy`)** sessions, **GCP billing/quota**, and **customer/vendor data** across separate companies on a single Chromebook using dedicated Linux users in Crostini, accessed simultaneously from **Termius** over **Tailscale**.

---

## Why a Single Linux User Risks Cross-Billing & Data Contamination

Both `agy` and Google Cloud CLI tools store state globally per `$HOME` and per user keyring:

- **Antigravity CLI (`agy`):** Stores its active OAuth profile/tokens in the user keyring (separate from `gcloud`), and stores its GCP project (`"gcp.project"`), `trustedWorkspaces`, permissions, conversation transcripts, and custom rules/skills under `~/.gemini/antigravity-cli/` (e.g., `settings.json`).
- **Google Cloud (`gcloud` & ADC):** Stores active accounts and configurations in `~/.config/gcloud/`, Application Default Credentials in `~/.config/gcloud/application_default_credentials.json`, and project overrides like `GOOGLE_CLOUD_PROJECT` / `GCLOUD_PROJECT` in `~/.bashrc`.

Because `gcloud auth application-default set-quota-project` does **not** switch the `agy` login or `agy`'s `"gcp.project"`, sharing one Linux user across companies makes it easy to accidentally bill the wrong account/project or expose one company's workspace context to another.

---

## Chromebook Options: Why Separate Linux Users Wins for Mobile

| Approach | Billing & Data Isolation | Simultaneous Tailscale + Termius Access |
| :--- | :--- | :--- |
| **Separate ChromeOS Profiles** | Strongest (separate ChromeOS Drive, browser, and Crostini VM) | **No** — inactive ChromeOS profiles do not keep their Crostini containers running when switched away |
| **Separate Linux Users (1 Crostini container)** | Strong per-`$HOME` isolation (`agy`, `gcloud`, ADC, SSH keys, workspaces) | **Yes** — one `tailscaled` + `sshd` serves all users simultaneously |
| **Same Linux User + flags** | Weak (shares `agy` keyring, history, and `$HOME` configs) | Yes, but error-prone |

> **Shared ChromeOS Folders Caveat:** Any folder shared from ChromeOS into Linux (such as `/mnt/shared/GoogleDrive`) is mounted at the container level. Restrict permissions or avoid sharing sensitive folders into the container if strict OS-level separation is required.

---

## Step-by-Step Setup

All OS user and SSH setup is performed **once** from your primary Crostini terminal session (using `sudo`). You do **not** need to switch ChromeOS profiles.

### 1. Create the Dedicated Linux User & Lock Down Home Directories

```bash
# Example: creating a dedicated user for a second company (e.g., slingshot)
sudo adduser slingshot

# Prevent users from browsing each other's home directories
sudo chmod 700 /home/$USER /home/slingshot
```

### 2. Configure SSH Key Access for Termius

Ensure `sshd` and `tailscaled` are running:

```bash
systemctl is-active ssh tailscaled
```

Add your Termius public SSH key to the new user's `authorized_keys` (or use Tailscale SSH if enabled on your tailnet):

```bash
sudo mkdir -p /home/slingshot/.ssh
sudo chmod 700 /home/slingshot/.ssh

# Paste your Termius public key into /home/slingshot/.ssh/authorized_keys
sudo tee /home/slingshot/.ssh/authorized_keys >/dev/null <<'EOF'
ssh-ed25519 AAAA...your-termius-public-key...
EOF

sudo chmod 600 /home/slingshot/.ssh/authorized_keys
sudo chown -R slingshot:slingshot /home/slingshot/.ssh
```

### 3. Authenticate `gcloud`, ADC, and `agy` Inside the New User

Switch into the new user so all tokens and configs land in `/home/slingshot/` instead of your primary `$HOME`:

```bash
sudo -iu slingshot
```

Inside the `slingshot` shell:

```bash
# 1. Authenticate gcloud and set the company's GCP project
gcloud init --no-launch-browser
gcloud auth application-default login --no-browser
gcloud auth application-default set-quota-project <COMPANY_GCP_PROJECT_ID>

# 2. Launch Antigravity CLI and sign in with the company's account
agy
```

> **Tip:** When `gcloud` or `agy` prints a login URL, open it in a browser profile (or on your phone) signed into that company's Google account, then paste the authorization code back into the terminal.
>
> If you later need to switch accounts in an existing user, run `/logout` inside the `agy` TUI (or `agy logout`), check `"gcp.project"` in `~/.gemini/antigravity-cli/settings.json`, and check `~/.bashrc` for any hardcoded `GOOGLE_CLOUD_PROJECT` / `GCLOUD_PROJECT` exports.

### 4. Configure Two Hosts in Termius (Phone)

In **Termius**, create a separate Host entry for each company pointing to the **same Tailscale IP or MagicDNS name** of your Chromebook's Crostini container, using each Linux username:

- **Host 1 (Primary Company):** `<tailscale-ip-or-magicdns>` · Username: `<primary-user>`
- **Host 2 (Second Company):** `<tailscale-ip-or-magicdns>` · Username: `slingshot`

### 5. Use `tmux` to Keep Mobile Sessions Alive

Inside each user's SSH session, run `tmux` so `agy` stays alive across phone sleep or network switches:

```bash
# Start a named session
tmux new -s agy

# Reattach later from Termius
tmux attach -t agy
```

---

## Verification Checklist

Run these inside each user's Termius session to confirm complete separation:

```bash
whoami
gcloud config list
gcloud auth list
```

And at the top of `agy`, verify both lines match the intended company:
- Account email (e.g. `user@company.com`)
- `GCP Project: <COMPANY_GCP_PROJECT_ID>`
