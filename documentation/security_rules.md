Here's the full picture. Your app is already ~70% of the way there — you have orgs, RBAC, per-user email_accounts, RLS isolation, and Gmail OAuth+sync. What's missing is (a) the Google verification that lets external companies connect, and (b) Gmail push via Pub/Sub (today you only poll, 30s→30min). Two separate problems:

Part 1 — Letting private companies connect their email
The real gate: Google OAuth verification (start this first — it has weeks of lead time)
Gmail read/modify are Google "restricted scopes." To let any company connect (not just your test users) you must:

Set the OAuth consent screen to External → Published.
Pass Google OAuth app verification (brand/domain review).
Pass an annual CASA security assessment (third-party, ~weeks + $$$) — required for restricted Gmail scopes in production.
Until that's done you're capped at 100 test users and users see an "unverified app" warning. Nothing else here matters until this is in motion, so kick it off now.

Two onboarding models — pick per tier
Model	How a company joins	Best for
Per-user connect (OAuth)	Each employee clicks "Connect Google" and consents	Start here — works with your existing flow, zero new Google infra
Domain-wide delegation	The company's Workspace super-admin authorizes your service account once in Admin Console; you impersonate any user in the domain	Enterprise tier — "admin onboards the whole company once," no per-employee consent
Recommendation: ship per-user connect now (you basically have it), add domain-wide delegation as the "Enterprise" onboarding later.

Mapping to what you already have
Company = organization (you have orgs + members + RBAC).
Employee mailbox = email_accounts row, already RLS-scoped per user — so tenant isolation is already solved. A company's data can't leak to another; that's the RLS work you shipped earlier.
Part 2 — Pub/Sub realtime (Gmail push)
This replaces polling with instant delivery. Architecture:

One GCP project → enable Gmail API + Pub/Sub API.
Create a topic (e.g. gmail-sync) and grant Gmail permission to publish to it:

gcloud pubsub topics create gmail-sync
gcloud pubsub topics add-iam-policy-binding gmail-sync \
  --member=serviceAccount:gmail-api-push@system.gserviceaccount.com \
  --role=roles/pubsub.publisher
(This is exactly why your "MyTopic" dropdown was empty earlier — the topic + this binding must exist first.)
Push subscription → delivers to a new backend webhook POST /gmail/push (HTTPS, OIDC-verified).
Per mailbox, call users.watch {topicName, labelIds:["INBOX"]} → returns a historyId; store it on the account.
On each push Google sends {emailAddress, historyId} → you call users.history.list(startHistoryId=stored) to fetch only the changed messages and upsert them (a partial sync, not a full poll).
Renew watch weekly (it expires after 7 days) via a small daily worker.
Keep the poller as fallback for non-Gmail (IMAP/Outlook) and when push lags.
Concrete codebase changes
Schema: email_accounts += history_id BIGINT, watch_expiration TIMESTAMP.
New route: POST /gmail/push (public + Google-OIDC-token-verified) → partial-sync handler.
New module email/push.rs: start_watch(), handle_history(), renew_watches() (wired into startup.rs alongside the existing sync worker).
Env: GMAIL_PUBSUB_TOPIC, GMAIL_PUSH_AUDIENCE.
Frontend: nothing required — the inbox already polls; push just makes backend data fresher (optionally push a WS ping to refresh the open inbox instantly).
What I'd do next
The Pub/Sub push pipeline is buildable right now and is independent of the Google paperwork — it'll immediately fix the "inbox not updating immediately" complaint from earlier, even for your current accounts.

Two questions to aim it:

Onboarding model — per-user connect only for now, or do you also want domain-wide delegation (needs a Workspace you control + admin steps)?
Want me to start building the Gmail push pipeline (schema + /gmail/push route + watch/renew workers, poller kept as fallback), or keep this as a plan for now?
Note: since restricted-scope verification/CASA gates external companies, in the meantime you can pilot with a handful of companies as OAuth test users (the 100-user cap) while verification is in flight.

HIPAA, FedRAMP
Short version: HIPAA is achievable and mostly paperwork + BAAs; FedRAMP is a 12–24 month, $500k–$2M+ program you should not touch without a federal customer sponsor. Both interact with the fact that email content flowing through your servers is regulated data. Here's the honest breakdown against your actual stack (single EC2 + docker-compose, Postgres, AES-256-GCM/HKDF, RBAC, RLS, audit_logs, Gmail API).

HIPAA (needed if any customer is healthcare — email/chat can contain PHI)
There is no HIPAA "certification" — it's self-attested safeguards + contracts. The moment a covered entity puts patient data in your app, you're a Business Associate. What that requires:

Contracts (the blocker):

Sign a BAA with each customer.
Sign BAAs with your subprocessors that touch PHI:
Google — the Gmail API data is PHI; Google's Workspace BAA can cover Gmail, but only under their covered-services terms.
AWS — you must sign the AWS BAA and use only HIPAA-eligible services. Your current single commercial EC2 + in-container Postgres is not a compliant pattern — you'd move to RDS (encrypted), proper backups, etc.
Technical safeguards — where you already stand:

Requirement	Your app today	Gap
Encryption at rest	✅ AES-256-GCM + HKDF	Move key mgmt to KMS/HSM (not env-var AES_KEY)
Encryption in transit	✅ TLS/HTTPS	fine
Access control	✅ RBAC + RLS per-user	enforce MFA, minimum-necessary
Audit logging	✅ audit_logs	Need PHI-access audit trail + retention (6 yrs)
No PHI in logs	⚠️ dev.log writes to disk	Scrub — email bodies/subjects must never hit logs
Process safeguards (the real work): written policies, annual risk assessment, incident-response + breach-notification plan, workforce training, DR/backup. Optionally get HITRUST certified (the recognized way to prove HIPAA to enterprises).

Timeline: ~2–4 months of policy + BAAs + a few technical fixes. Realistic for you.

FedRAMP (only if you sell to US federal agencies)
This is a different universe — a formal NIST 800-53 authorization, not a checklist you self-attest.

Infrastructure: must run on AWS GovCloud / Azure Gov (FedRAMP-authorized). Your commercial EC2 doesn't qualify — full migration.
Controls: Moderate baseline ≈ 325 controls; full SSP, continuous monitoring, POA&Ms.
Assessment: independent 3PAO audit + an agency sponsor (or the JAB/PMO).
Crypto: FIPS 140-2/3 validated modules — your aes-gcm Rust crate is not FIPS-validated; you'd move crypto to AWS KMS / a validated module.
People/ops: US-persons handling, defined authorization boundary, vuln scanning, pen tests, MFA (PIV/CAC), etc.
Cost/time: typically $500k–$2M and 12–24 months.
My honest advice: don't pursue FedRAMP unless you have a committed, sponsoring federal customer and funding. If you want government-adjacent (state/local), StateRAMP is lighter. For everyone else, the thing enterprises actually ask for is SOC 2 (below).

Recommended order (pragmatic)
SOC 2 Type II first. This is what private companies actually request in procurement. ~3–6 months, and it reuses controls you already have (RBAC, RLS, encryption, audit). Do this before chasing HIPAA/FedRAMP.
HIPAA if you target healthcare — BAAs (Google + AWS) + risk assessment + log scrubbing + KMS. Bundle the evidence with SOC 2.
CASA (from the Gmail restricted-scope verification we discussed) — overlaps heavily with SOC 2/HIPAA evidence; sequence it alongside.
FedRAMP — parking-lot until a federal deal is real.
Concrete near-term changes these all share
Key management: move AES_KEY from env → AWS KMS (required for HIPAA/FedRAMP, strong for SOC 2).
Managed, BAA-covered infra: EC2-in-container Postgres → encrypted RDS + automated backups/DR.
Log hygiene: guarantee no email/PHI content in dev.log or tracing.
Enforce MFA, US data residency, audit retention.
Want me to (a) produce a SOC 2 / HIPAA readiness checklist mapped to specific files/controls in this repo, or (b) start on a concrete technical item like moving encryption to KMS or scrubbing PHI from logs? I'd start with SOC 2 + HIPAA; FedRAMP isn't worth engineering for yet.

Until that's done you're capped at 100 test users and users see an "unverified app" warning. Nothing else here matters until this is in motion, so kick it off now.
Do I need to complete all 100 test emails verification to get as verified app ?
No — that's a common misread. The "100" is a ceiling, not a quota you have to fill.

Here's what it actually means:

The 100 is a cap while your app is in "Testing" mode
In the Google Cloud Console → OAuth consent screen, your app has a publishing status: Testing or In production.
While in Testing, only Google accounts you manually add to the "Test users" list can use the app — and that list is capped at 100 max.
You can have 1 test user or 100. There's no requirement to add all 100, and nothing to "complete." Every test user still sees the "Google hasn't verified this app" warning — that's expected in Testing mode.
Becoming a verified app is a separate action (unrelated to test-user count)
To remove the warning and let anyone connect (no 100 cap), you:

Set publishing status to In production.
Submit for verification — Google reviews: app branding, verified domain ownership, a privacy policy URL, justification for each scope, and usually a demo video showing the OAuth flow + how you use the data.
Because Gmail read/modify are restricted scopes, also complete the CASA security assessment (annual, third-party).
Google approves → warning gone, unlimited users.
You can submit for verification with zero test users if you want — the two things are independent.

Practical takeaway
"Kick it off now" = start the verification submission (consent screen config, domain verification, privacy policy, scope justification, then the CASA assessment).
Add just a few test users (yourself + a couple of pilot company accounts) so you can keep developing/piloting while verification is in flight. Don't waste time filling the list to 100.
One caveat: if you flip to In production before verification completes, Gmail's restricted scopes stay blocked for non-test users until Google approves — so keep piloting via the Testing test-user list until you're verified.