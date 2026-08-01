# Mailbox OAuth verification checklist (Gmail / Outlook)

How to take the email-account connect flow from "works for me + a few testers" to
"any customer can connect their mailbox." This is almost entirely a **provider
approval process**, not a code change — the connect/sync/send code already exists
(Gmail OAuth in [email/oauth_flow.rs](../../backend/crates/wayve-server/src/email/oauth_flow.rs),
send in [email/send.rs](../../backend/crates/wayve-server/src/email/send.rs)).

> TL;DR — **Today:** up to 100 Google test users + Microsoft users can connect
> (with an "unverified" warning). **To go public:** Google needs app verification +
> an annual **CASA** security assessment (because we read message bodies); Microsoft
> needs app registration + publisher verification. **Custom IMAP needs no review.**

---

## Google — scope tier (decides how heavy this is)
Google sorts requested scopes into three tiers:

| Tier | Example Gmail scopes | Review needed |
|------|----------------------|---------------|
| Non-sensitive | profile, email | consent screen only |
| **Sensitive** | `gmail.send` (send only) | brand + scope verification |
| **Restricted** | `gmail.readonly`, `gmail.modify`, `gmail.compose`, `https://mail.google.com/` (read message **content**) | verification **+ annual CASA security assessment** |

**This app reads and stores message bodies → it is in the RESTRICTED tier → CASA
applies.** (Send-only on `gmail.send` would avoid CASA, but showing inbox content
unavoidably needs a restricted scope.)

## Google — checklist
Prerequisites (host on fluxze.com):
- [ ] **Privacy Policy** published and linked.
- [ ] **Terms of Service** published and linked.
- [ ] **Limited Use disclosure** — explicitly state you comply with the Google API
      Services User Data Policy *Limited Use* requirements: no ads use, no selling/
      transferring Gmail data, limited human access, used only to provide the feature.

OAuth consent screen (Google Cloud Console → APIs & Services → OAuth consent screen):
- [ ] App name, logo, support email, developer contact email.
- [ ] Authorized domains (fluxze.com).
- [ ] App home page, Privacy Policy URL, Terms URL.
- [ ] Add the exact scopes you use, each with a written justification.
- [ ] **Verify domain ownership** in Google Search Console for every domain used.

Pilot, then submit:
- [ ] Keep publishing status **"Testing"** to onboard **≤100 test users** now
      (they can connect, but see "Google hasn't verified this app").
- [ ] Move to **"In production"** and **submit for verification**.
- [ ] Provide a **demo video** showing the OAuth grant and how the mail data is used.
- [ ] **Restricted-scope security assessment (CASA):** engage a Google-authorized
      third-party assessor (e.g. Bishop Fox, Leviathan, NCC, TAC Security, etc.).
      Expect **cost (typically a few thousand USD/yr)** and **several weeks**. It
      audits how you protect the data: encryption at rest (we have AES-256-GCM),
      access control, retention/deletion, incident response, secrets handling.
- [ ] **Ongoing:** CASA must be **renewed annually**; keep policies + consent screen current.

**Realistic first-time timeline:** sensitive-only ≈ days–weeks; **restricted + CASA ≈
several weeks to a few months.** Minimize scope to the narrowest that works.

---

## Microsoft (Outlook / Microsoft 365) — checklist
Lighter than Google; no paid CASA-equivalent for these delegated scopes.
- [ ] **Register the app** in Entra ID (Azure AD): redirect URIs, delegated Microsoft
      Graph scopes — `Mail.Read`, `Mail.Send`, `offline_access`, `User.Read`.
- [ ] **Publisher verification** (verify your org as a Microsoft publisher) → removes
      the "unverified publisher" prompt.
- [ ] Set the app **multi-tenant** so users from any org can connect.
- [ ] Note consent model: `Mail.Read`/`Mail.Send` (delegated) are usually
      **user-consentable**, but tenants that restrict user consent require a
      **tenant admin** to consent for their org.
- [ ] Optional: **Microsoft 365 app certification** for extra trust.

---

## Custom IMAP / SMTP — no verification
For any other provider, the user supplies their own credential (an **app password**)
and we verify it with a test login — **no Google/Microsoft review at all.** This is
the no-approval fallback path for "any provider" (worse UX/security than OAuth; note
Google/Workspace can be connected this way too, but Workspace admins often disable
IMAP/app-passwords).

---

## Sequencing / bottom line
1. **Now (no approval):** pilot with ≤100 Google test users + Microsoft users; offer
   custom IMAP for everyone else.
2. **Go public — Microsoft first** (cheaper/faster): app registration + publisher
   verification + multi-tenant.
3. **Go public — Google:** policies → consent screen → domain verification →
   verification submission → **CASA** (budget money + weeks, annual renewal).
4. Keep requested scopes minimal; revisit if a send-only flow can use the
   non-restricted `gmail.send`.

*Documentation only — this does not change OAuth scopes or code. A follow-up can
audit the exact scopes the app requests today (sensitive vs restricted) to confirm
the CASA requirement.*
