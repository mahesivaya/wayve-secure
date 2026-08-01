# Connecting GitHub to the workspace (per-org repos in projects)

> **Status: design / how-to spec.** This integration was implemented and then
> rolled back from the codebase. This document describes how it works and how to
> enable it, so it can be re-applied or re-implemented. Where it names files,
> they are the paths the implementation used.

## What it does

An **organization owner** connects their organization's GitHub once, then links
specific repositories to **workspace projects**. Anyone on the team can then open
a project and browse that repo's code (file tree, commits, CI runs) inside the
app — no GitHub login per user.

Each business is isolated to **their own** repositories: connections are
per-organization, and a member can only reach a repo their org explicitly linked.

## Why a GitHub App (not a PAT or OAuth App)

A **GitHub App** is installed per-account. The owner picks which repos to grant
in GitHub's own UI, and the server mints short-lived **installation access
tokens** (1 h, signed from the App's private key) on demand — so there is **no
long-lived secret per org** to store, and access survives the connecting user
leaving. A single shared Personal Access Token can't isolate tenants; OAuth user
tokens are tied to one user. Hence: GitHub App.

## One-time setup (platform owner)

Register one GitHub App and set three platform secrets. Not automatable.

GitHub → Settings → Developer settings → **GitHub Apps → New GitHub App**:

| Field | Value |
| --- | --- |
| Name | anything unique (its slug → `GITHUB_APP_SLUG`) |
| Setup URL | `https://<your-host>/api/integrations/github/setup/callback` — the post-install redirect that carries `installation_id` + `state` |
| Webhook | optional / off (event delivery is a later phase; needs a public URL) |
| Repository permissions | **Contents: Read-only**, **Metadata: Read-only** (+ **Actions / Pull requests: Read-only** to populate the viewer's CI/PR tabs) |

Then copy the **App ID**, generate a **private key** (`.pem`), and set:

```
GITHUB_APP_ID=<numeric app id>
GITHUB_APP_SLUG=<app slug>
GITHUB_APP_PRIVATE_KEY=<PEM>     # Docker env_file can't hold multi-line — see note
```

> **Private key in Docker:** `env_file` can't hold a multi-line value. The loader
> accepts either `GITHUB_APP_PRIVATE_KEY_PATH` (a mounted `.pem`) or
> `GITHUB_APP_PRIVATE_KEY` as one line with literal `\n` escapes (it expands
> them). One-line form: `awk 'NF{printf "%s\\n",$0}' app.pem`.

## How an owner connects a repo (the flow)

1. **Open a project** → `/projects/:id`. If the org hasn't connected GitHub yet,
   the owner sees **Connect GitHub**.
2. **Connect GitHub** → the backend returns the App install URL (with a signed
   `state` binding the org), and the browser is redirected to GitHub.
3. **Install + pick repos** on GitHub's screen → GitHub redirects back to the
   Setup URL with `installation_id` + `state`; the backend records the
   installation for that org (`github_installations`).
4. **Link a repo to the project** → the owner picks from the installation's repos
   (the picker lists them) and the choice is saved (`project_github_links`).
5. **Browse** → the project page now renders the repo's tree, commits, and CI for
   the whole team. Re-pointing or unlinking is owner-only.

Non-owners see the linked repo read-only; they can't connect or link.

## Permissions

All write actions (connect, link, unlink, disconnect) are gated to the **org
owner** via `rbac::require_owner` + organization scope — the same gate that
guards project creation. Reads (list the linked repo, browse code) are open to
any member of the org. The UI hides owner-only controls for everyone else, but
the backend enforces it regardless.

## How it works under the hood

- **Tables.** `github_installations` (one row per org: `organization_id`,
  `installation_id`, `account_login`) and `project_github_links` (one repo per
  project: `project_id`, `organization_id`, `github_owner`, `github_repo`).
- **Token minting** (`integrations/github_app.rs`). Build an RS256 **App JWT**
  from the private key → exchange for an **installation token** via
  `POST /app/installations/{id}/access_tokens` → cache ~55 min.
- **Endpoints** (`integrations/github_routes.rs`, owner-gated):
  `GET /api/integrations/github/setup/start` (returns the install URL),
  `GET …/setup/callback` (records the installation),
  `GET …/github/repos` (lists installation repos),
  `PUT/DELETE/GET /api/projects/{id}/github` (link / unlink / read).
- **Code browsing** reuses the existing GitHub reverse proxy
  (`github_proxy.rs`). The key change vs. the platform-only proxy: for an
  organization caller it (a) uses **that org's installation token**, and
  (b) **only forwards a repo the org has linked** — plus the response cache is
  namespaced per org so two tenants can never share cached data.
- **Frontend.** The repo browser (`github/GitHubRepo.tsx`) takes `owner`/`repo`
  as props; the project page (`projects/ProjectDetail.tsx`) drives connect →
  pick → browse; the sidebar project entry links to `/projects/:id`.

## Limitations (current design)

- **One repo per project** (the schema's primary key). Multiple repos per project
  would relax that to a composite key.
- **Read-only.** Browsing only — no opening PRs or dispatching workflows (would
  need broader App permissions).
- **Webhooks deferred.** A receiver exists (`integrations/github.rs`, HMAC-
  verified) but only logs; a project activity feed would map `installation.id`
  → org and needs a publicly reachable URL.
