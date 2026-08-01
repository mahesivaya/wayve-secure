# Testing payments & upgrades locally

Billing in dev uses **Stripe test mode**. The keys are already set in
`backend/.env` (`STRIPE_SECRET_KEY=sk_test_…`, `STRIPE_PUBLISHABLE_KEY=pk_test_…`),
and the paid plans in the `plans` table carry test-mode `stripe_price_id`s.

## Why upgrades "don't work" out of the box

A subscription is created as `status='incomplete'` and only flips to
`active` when Stripe delivers a webhook (`customer.subscription.updated`,
`invoice.paid`, …) to **`/billing/webhook`** — see
[`billing/webhook_handler.rs`](../../backend/crates/wayve-server/src/billing/webhook_handler.rs).
The handler is **root-mounted at `/billing/webhook`** (not under `/api`).

Stripe can't POST to `localhost`, so in dev that webhook never arrives and the
upgrade silently never activates. (Prod works because `https://fluxze.com/billing/webhook`
is a registered, publicly reachable endpoint.) You can confirm a dev box has
never received one:

```sql
SELECT count(*) FROM webhook_events;   -- 0 → no webhook has ever landed
```

## Fix: forward webhooks to your local backend

One-time:

```bash
brew install stripe/stripe-cli/stripe   # if you don't have it
stripe login
```

Then, from `infra/`:

```bash
just stripe-webhooks    # = stripe listen --forward-to localhost:8080/billing/webhook
```

Copy the `whsec_…` it prints into `backend/.env` as `STRIPE_WEBHOOK_SECRET`,
then `just restart-backend`. Leave `just stripe-webhooks` running in a terminal
while you test. Now an upgrade will: create the subscription → confirm payment
with a [test card](https://stripe.com/docs/testing) (`4242 4242 4242 4242`,
any future expiry/CVC) → receive the activation webhook → flip to `active`.

You can also fire events without clicking through the UI:

```bash
just stripe-trigger invoice.paid
```

## Note: dev logs

`backend/logs/dev.log` is not populated in the Docker dev stack — use
`just logs-backend` (`docker logs -f rwayve_backend_dev`) to watch billing
activity (`target = "billing"`).
