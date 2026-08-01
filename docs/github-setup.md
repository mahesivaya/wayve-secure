# GitHub setup for `rwayve`

How to get a new dev machine connected to this repo and pushing/pulling cleanly. The remote lives at:

```
git@github.com:mahesivaya/wayve.git
```

You have two ways to authenticate with GitHub: **SSH** (recommended, no expiring tokens) or **HTTPS + Personal Access Token (PAT)** (needed for some CI/scripted contexts and for HTTPS clones). Pick one for day-to-day use; SSH is what the repo is currently configured for.

---

## Option A — SSH (recommended)

### 1. Generate a key (skip if you already have `~/.ssh/id_ed25519`)

```bash
ssh-keygen -t ed25519 -C "your-github-email@example.com"
# Press Enter to accept the default path (~/.ssh/id_ed25519).
# Pick a passphrase you'll remember — or leave empty for unattended use.
```

If you already have a key, list them:

```bash
ls -la ~/.ssh/id_*.pub
```

### 2. Add the key to the ssh-agent (so you don't retype the passphrase)

macOS:

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Add this to `~/.ssh/config` so the key is loaded automatically and (on macOS) the passphrase is pulled from Keychain:

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  AddKeysToAgent yes
  UseKeychain yes
```

### 3. Add the **public** key to your GitHub account

```bash
pbcopy < ~/.ssh/id_ed25519.pub   # copies to clipboard on macOS
```

Then go to:

> GitHub → click your avatar (top right) → **Settings** → **SSH and GPG keys** → **New SSH key**

- **Title:** something memorable like `MacBook — rwayve`
- **Key type:** `Authentication Key`
- **Key:** paste

Click **Add SSH key**. GitHub may prompt you to confirm with your password / 2FA.

### 4. Test the connection

```bash
ssh -T git@github.com
# Expected: "Hi <your-username>! You've successfully authenticated…"
```

### 5. Clone the repo

```bash
git clone git@github.com:mahesivaya/wayve.git
cd wayve
```

If you already cloned over HTTPS and want to switch to SSH:

```bash
git remote set-url origin git@github.com:mahesivaya/wayve.git
git remote -v   # verify both fetch and push lines now use git@github.com
```

---

## Option B — HTTPS + Personal Access Token (PAT)

Use this if SSH is blocked on your network, or for scripts/CI that need an HTTP token. Otherwise prefer SSH.

### 1. Create a fine-grained PAT (preferred over the classic kind)

> GitHub → avatar → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**

Fill in:

- **Token name:** `rwayve-dev-<machine-name>` (so you can revoke per-machine).
- **Expiration:** 90 days is a sensible default. Long-lived tokens are a recurring source of leaks.
- **Resource owner:** your user (or the org, if `mahesivaya` is reassigned to an org later).
- **Repository access:** *Only select repositories* → pick `wayve`. Avoid "All repositories".
- **Repository permissions** — minimum needed:
  - **Contents:** Read and write *(required for `git push`/`pull`)*
  - **Metadata:** Read-only *(auto-checked)*
  - **Pull requests:** Read and write *(only if you'll use `gh pr` / API)*
  - **Workflows:** Read and write *(only if you'll edit `.github/workflows/*` from this machine — otherwise GitHub will reject the push)*
  - Leave everything else off.

Click **Generate token**. **Copy the token immediately** — GitHub will only show it once. It looks like `github_pat_…`.

### 2. Use the PAT with git

Easiest: install the GitHub CLI (`brew install gh`), run `gh auth login`, choose HTTPS, paste the PAT. `gh` configures git to use it as a credential helper.

Manual route:

```bash
git clone https://github.com/mahesivaya/wayve.git
cd wayve
# On the first push/pull, git will prompt for username + password.
# Username: your GitHub username
# Password: paste the PAT (NOT your GitHub password)
```

On macOS, store it in Keychain so you only do this once:

```bash
git config --global credential.helper osxkeychain
```

### 3. Rotate / revoke

> Settings → Developer settings → Personal access tokens → Fine-grained tokens → click token → **Revoke**

Revoke any token tied to a machine you no longer use. Re-generate when the expiry approaches; old tokens stop working silently.

### Classic PATs

Avoid unless something explicitly requires them (older third-party tools). They grant repo-wide scopes (e.g. `repo` includes every private repo you can read) rather than the per-repo permission matrix of fine-grained tokens.

---

## Sanity checks

After either flow:

```bash
# Confirm git knows who you are (matters for commit author)
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"

# Inside the repo
cd wayve
git fetch
git status
git pull --ff-only
```

If `git push` fails with `Permission denied (publickey)`, the SSH key isn't loaded or isn't registered with GitHub — go back to step 2/3 of the SSH section. If it fails with `Authentication failed`, your PAT is wrong, expired, or missing the **Contents: Read and write** permission on this repo.

---

## Repo-specific notes

- The default branch is **`main`**. PRs target `main`.
- Commits to `main` should pass `cargo test`, `npm test`, and the docker smoke (see [.github/workflows/smoke.yml](../.github/workflows/smoke.yml)).
- Never commit `.env*` files, `client_secret.json`, `*.pem`, or anything matching a secret pattern. `git status` lets you double-check before staging.
- If you accidentally pushed a secret, rotate the secret immediately and use [`git filter-repo`](https://github.com/newren/git-filter-repo) (not `filter-branch`) to scrub history. A revoked secret cannot be un-leaked, so rotation comes first.

---

## Troubleshooting cheatsheet

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` on push | SSH key not added to GitHub, or not loaded into ssh-agent | `ssh-add -l` to check loaded keys; re-paste the `.pub` into GitHub → SSH keys |
| `fatal: Authentication failed` over HTTPS | PAT expired or missing Contents write | Generate a new fine-grained PAT with Contents: read/write on `wayve` |
| `refusing to update ref … workflow` | PAT lacks **Workflows** permission and you changed a file under `.github/workflows/` | Regenerate PAT with the Workflows permission, or commit workflow changes from a machine using SSH |
| `Could not resolve host github.com` | DNS or VPN issue, not auth | Check network; `ping github.com` |
| `gh: command not found` | GitHub CLI not installed | `brew install gh` |
| Push hangs forever | SSH agent prompted for passphrase in a background terminal | Run `ssh-add ~/.ssh/id_ed25519` in the foreground and re-push |
