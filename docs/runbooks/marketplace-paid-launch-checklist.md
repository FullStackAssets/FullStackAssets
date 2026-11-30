# Marketplace paid-launch checklist (COMMERCE_DISABLED to first paid listing)

Status: **planning checklist only. Nothing in this document enables commerce.** Production checkout is intentionally `COMMERCE_DISABLED`, and enabling paid launch is a separate Human Authority decision (`README.md`, `docs/runbooks/marketplace-release.md` "Commerce boundary", `docs/runbooks/marketplace-supabase-production.md` "Commerce status"). This checklist records what a human must decide and do, based on what the code in this repository actually does at the time of writing.

Conventions:

- Paths are repository-relative.
- Secrets are referenced by name or by location only. Never write a secret value into this repository, a ticket, a chat, or a receipt.
- **unverified** marks anything that cannot be confirmed from code in this repository (live provider state, dashboard settings, deployed Edge Function secrets, or behaviour the code does not implement).

## 0. What the code does today (baseline)

| Area | Behaviour in code | Source |
| --- | --- | --- |
| Checkout gate | The Edge Function wires `checkout: commerceDisabled`. Its `create()` always throws HTTP 503 `COMMERCE_DISABLED` ("Paid launch is not enabled"). | `supabase/functions/marketplace-api/index.ts` (`commerceDisabled`, `createRouter({services:{... checkout:commerceDisabled}})`) |
| Webhook route | `POST /v1/payments/stripe/webhook` is handled before authentication, reads the raw body and the `stripe-signature` header, and returns 503 `PAYMENT_WEBHOOK_UNAVAILABLE` when `services.paymentEvents.handle` is absent. The Edge Function does **not** pass `paymentEvents`, so the webhook currently returns 503. | `apps/marketplace-api/src/router.mjs`; `supabase/functions/marketplace-api/index.ts` |
| JWT gate | `verify_jwt = false` for `marketplace-api`, so the router owns authentication and the webhook can be reached without a Supabase JWT. | `supabase/config.toml` |
| Stripe adapter | `StripePaymentAdapter` requires `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` (throws `STRIPE_SECRET_KEY_REQUIRED` / `STRIPE_WEBHOOK_SECRET_REQUIRED`). `createCheckout` requires `offer.provider_price_id` (`APPROVED_PROVIDER_PRICE_REQUIRED`), uses `mode: payment` for `ONE_TIME` and `subscription` otherwise, and stores `offer_ref` and `subject_ref` in session metadata. `verifyEvent` uses `webhooks.constructEvent` on the raw body. `normalizeEvent` strips the payload to ids, type, offer/subject refs, amount, currency and timestamp (no card data). | `apps/marketplace-api/src/payments/stripe.mjs`, `apps/marketplace-api/src/payments/adapter.mjs` |
| Signed and idempotent events | `createPaymentEventService.handle` verifies the signature (failure maps to 400 `INVALID_PAYMENT_SIGNATURE`), then in one `repo.transaction` looks up `(STRIPE, provider_event_id)`. A prior event returns its stored receipt (or `NOOP`), so a duplicate delivery does not fulfil twice. Otherwise it inserts the event, computes the next state through the injected `lifecycle`, applies it, and inserts a commerce receipt. | `apps/marketplace-api/src/services/payment-events.mjs`; tests `tests/marketplace/commerce/fulfillment.test.mjs`, `tests/marketplace/commerce/router.test.mjs` |
| Storage for events | Tables `payment_events` (PK `provider, provider_event_id`) and `commerce_receipts` (unique `provider, provider_event_id`, FK to `payment_events`) exist in migration 004. | `marketplace/db/migrations/004_commerce.sql` |
| Entitlement lifecycle | Pure function `applyCommerceEvent`. `checkout.session.completed` and `invoice.paid` give purchase `PAID`, subscription `ACTIVE`, entitlement `ACTIVE`. `invoice.payment_failed` gives a grace period only when `policy.grace_days>0`, otherwise `SUSPENDED`. `customer.subscription.deleted` gives `EXPIRED`. `charge.refunded` gives `REVOKED` only when `policy.full_refund===true` or `event.full_refund===true`, otherwise `PARTIALLY_REFUNDED` with the entitlement unchanged. `admin.revoke` needs `actor` and `reason_code`. Unknown types are `NOOP`. | `marketplace/commerce/lifecycle.mjs`; tests `tests/marketplace/commerce/lifecycle.test.mjs`, `tests/marketplace/commerce/paid-flow.acceptance.test.mjs` |
| Entitlement enforcement | Downloads and installations require an entitlement that is `ACTIVE`, inside `starts_at`/`expires_at`, allows the runtime, and satisfies the version policy. Otherwise `403 ENTITLEMENT_REQUIRED`. | `marketplace/customer/entitlements.mjs`, `apps/marketplace-api/src/services/downloads.mjs`, `apps/marketplace-api/src/db/customer-repository.mjs` |
| Free path | `/v1/acquire/free` only grants for active `FREE` offers with amount 0; paid offers are rejected with 409 `OFFER_NOT_FREE`. | `apps/marketplace-api/src/services/free-acquisition.mjs` |
| Offers | Publisher `createOffer` inserts offers with `active=FALSE`. `offerChangeRequiresHuman` returns true for any first non-FREE offer or a change to price, currency, license, redistribution or enterprise-only. | `supabase/functions/marketplace-api/index.ts` (`createOffer`), `marketplace/publisher/offers.mjs` |
| Human Authority | Publication approval requires app role `REVIEWER` and `context.human_authority`, which is resolved from `marketplace_human_authority_grants` with scope `MARKETPLACE_PUBLICATION` or `MARKETPLACE_ALL`. | `apps/marketplace-api/src/services/publisher.mjs`, `supabase/functions/marketplace-api/index.ts` |
| Release gates | `REQUIRED_GATES` includes `PAYMENT_RECONCILIATION` and `ENTITLEMENT_ISOLATION`. `verifyRelease` returns `BLOCK` if any gate is not `PASS`. `buildLaunchEvidence` requires units 1-8, release gates, enterprise gates and no unresolved CRITICAL findings. | `marketplace/release/gates.mjs`, `marketplace/launch/evidence.mjs`, `marketplace/bin/verify-marketplace-release.mjs`, `marketplace/bin/verify-marketplace-launch.mjs` |

## 1. Known code gaps that block a paid listing (resolve before step 6)

These were found by reading the code. Closing them is engineering work that itself needs review. None of them is done by this checklist.

1. **No production composition of the payment path.** No file under `supabase/` or `apps/` constructs `StripePaymentAdapter`, `createCheckoutService`, or `createPaymentEventService`. Only the tests reference them. The Edge Function hard-wires `commerceDisabled` and omits `paymentEvents`. Replacing `commerceDisabled` is the code change that turns checkout on, so it must be made under the approval in step 1.
2. **No Postgres repository for payment events.** `createPaymentEventService` needs `repo.transaction` with `getPaymentEvent`, `insertPaymentEvent`, `getCommerceState`, `applyCommerceState` and `insertCommerceReceipt`. These names appear only in the service and in test doubles. Nothing persists `purchases`, `subscriptions` or `entitlements` rows from a payment event. `applyCommerceState` and `getCommerceState` are optional-chained, so a repository without them silently records a generic `RECORDED` receipt and grants nothing.
3. **Event field mismatch.** The service inserts `{provider, ...normalized, normalized_payload}` with the key `type`. The `payment_events` table column is `event_type` and is `NOT NULL`. A repository must map this explicitly (**unverified**, because no repository exists).
4. **`offers.provider_price_id` does not exist in any migration.** `grep` finds it only in `stripe.mjs` and its test. `offers` has `currency` and `amount_minor` but no provider price reference, so a paid offer cannot currently satisfy `APPROVED_PROVIDER_PRICE_REQUIRED` without a schema change.
5. **No code path sets `offers.active=TRUE`.** `createOffer` inserts `FALSE` and nothing in the repository updates it. `getActiveOffer` filters on `active=TRUE`. How the existing FREE offers were activated is **unverified** (probably a manual SQL step, not recorded here).
6. **Lifecycle policy is never supplied.** `createPaymentEventService` calls `lifecycle(current, normalizedEvent)` with no policy argument. As written, `invoice.payment_failed` always suspends (no grace) and `charge.refunded` always yields `PARTIALLY_REFUNDED`, because `normalizeEvent` does not emit `full_refund`. A full refund therefore cannot revoke an entitlement through the webhook path until policy or `full_refund` is wired in. The refund test only passes because it passes `full_refund:true` directly.
7. **State vocabulary mismatches with the schema.** The lifecycle can emit purchase status `PARTIALLY_REFUNDED` and entitlement status `PENDING`. `purchases.state` allows only `PENDING, PAID, REFUNDED, FAILED, CANCELLED`, and `entitlements.status` allows only `ACTIVE, SUSPENDED, EXPIRED, REVOKED` (`marketplace/db/migrations/002_customer_library.sql`). The lifecycle also emits `grace_until`, but `entitlements` has only `expires_at`.
8. **Refund, invoice and subscription events may not carry `offer_ref` and `subject_ref`.** Those refs are set only as Checkout Session metadata (`stripe.mjs`). `charge.refunded`, `invoice.*` and `customer.subscription.deleted` carry a different object. `normalizeEvent` reads `data.object.metadata`, so those events can normalize with `offer_ref` and `subject_ref` of `null`. Nothing in the repository maps `provider_customer_id` or `provider_subscription_id` back to a subject. Whether Stripe copies metadata onto these objects depends on how the Stripe objects are created (**unverified**).
9. **No code route for `admin.revoke`.** The lifecycle supports it (actor and reason required), but no router path or service calls it. Manual revocation is therefore a direct database action today (`purchases`/`entitlements` are server-only: RLS on, browser roles revoked, `marketplace/db/migrations/007_supabase_production_hardening.sql`).
10. **No test asserts `COMMERCE_DISABLED`.** `grep` finds the string only in `index.ts` and the docs. Add a regression test before changing the gate.

## 2. Ordered checklist

Each step has an owner. "Human" means a named person with Human Authority. "Eng" means an engineer acting under that approval. Mark each step with date, actor and an evidence reference before moving on.

### Step 1. Human Authority approval record (Human)

- [ ] Decide explicitly, in a written record, to proceed with paid launch for a named first listing. The README states paid launch needs "separate Human Authority approval". The repository has no schema or code for a paid-launch approval record, so the form of the record is **unverified**. Store it outside the repo or in a reviewed doc, and cite it in every later step.
- [ ] Record: approver identity, date, scope (one product, one offer, currency, price, license policy), and that the approval does not extend to other listings.
- [ ] Confirm the approver holds an `ACTIVE` row in `marketplace_human_authority_grants` with scope `MARKETPLACE_PUBLICATION` or `MARKETPLACE_ALL` (`supabase/functions/marketplace-api/index.ts`). Payment success is evidence, not authority (`docs/runbooks/marketplace-supabase-production.md`, "Authority boundary"). Note this grant covers publication approval. It is **not** a commerce-enable switch, because no such switch exists in code.
- [ ] Choose the first listing: one product with a `PUBLISHED` version and an `ACTIVE` availability row (`approveReview` in `index.ts` sets both). The existing first cohort is all `FREE` (`marketplace/launch/first-cohort.mjs`), so a paid listing needs a new non-FREE offer.
- [ ] Decide refund policy and grace policy in writing (full versus partial refund effect on the entitlement, `grace_days`). The code requires these as inputs (gap 6).

### Step 2. Stripe account and secret handling, by reference only (Human, then Eng)

- [ ] Human opens or designates the live Stripe account and a separate test-mode account or mode. Account ownership, tax and payout setup are **unverified** (outside the code).
- [ ] Secrets are named only: `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` (read by `apps/marketplace-api/src/payments/stripe.mjs`). Store them as Supabase Edge Function secrets for project `fbwoqjxgyczsyjkbglbb`. How secrets are set in this project is **unverified** from the repo. Existing runtime secrets `SUPABASE_URL`, `SUPABASE_DB_URL`, `SUPABASE_JWKS` and `SUPABASE_SECRET_KEY` are read in `index.ts`.
- [ ] Use test-mode values first, then live values only as the final action in step 10. Use a restricted Stripe key limited to Checkout Sessions (and refunds if refunds are issued by API). Whether the key's permissions satisfy the calls in `stripe.mjs` (`checkout.sessions.create`, `webhooks.constructEvent`) is **unverified**.
- [ ] Never commit, paste, log or screenshot key values. The code does not log them. Test fixtures use obviously fake placeholders, and none should be copied into runbooks.
- [ ] Record a rotation procedure and owner (**unverified**; no rotation tooling in repo).

### Step 3. Engineering changes under the approval (Eng, reviewed)

Do on a feature branch with review. Do not change authority or approval code.

- [ ] Implement the Postgres payment repository (gap 2) mapping to `payment_events`, `commerce_receipts`, `purchases`, `subscriptions` and `entitlements`, inside one transaction (gap 3, 7). Keep the `(provider, provider_event_id)` primary key as the idempotency guard.
- [ ] Add a migration for the provider price reference on offers (gap 4) and an audited path for setting `offers.active` (gap 5), requiring the Step 1 approval.
- [ ] Wire `createCheckoutService`, `StripePaymentAdapter` and `createPaymentEventService` in `supabase/functions/marketplace-api/index.ts`, replacing `commerceDisabled` only for the approved environment (gap 1). Fail closed if either Stripe secret is missing.
- [ ] Supply lifecycle policy and refund detail (gaps 6, 8). Add an authorized revoke path if wanted (gap 9).
- [ ] Add a `COMMERCE_DISABLED` regression test and tests for each gap above (gap 10). Run the full suite from `README.md` ("Full verification") plus both verify scripts.
- [ ] Apply any new migration to production through the same reviewed process as migrations 001-009. Keep RLS on and direct `anon`/`authenticated` privileges revoked, as in `007_supabase_production_hardening.sql`. New tables must follow that pattern (**unverified** for new objects until written).

### Step 4. Offer and listing preparation (Human and Eng)

- [ ] Create the Stripe Product and Price (test mode first) for the approved offer. The currency and amount must equal the offer's `currency` and `amount_minor` (`marketplace/publisher/offers.mjs` validates a three-letter uppercase currency and integer minor amount). Whether the code cross-checks the Stripe price against the offer is **unverified** and appears not to.
- [ ] Create the offer via `POST /v1/publisher/products/{id}/offers` (inactive on creation), then record the Stripe price id on it through the new path from step 3.
- [ ] Submit the publication review packet (`marketplace/publisher/review-packet.mjs` requires `offer_license_diff`, among other fields). A reviewer with a Human Authority grant approves it. `offerChangeRequiresHuman` is true for a first paid offer, so this is a human decision. Whether `approveReview` itself enforces the offer diff is **unverified** (it checks the version hash only).
- [ ] Activate the offer only after steps 5 and 6 pass.

### Step 5. Webhook endpoint registration and signature secret (Eng, Human confirms)

- [ ] Endpoint URL: `https://fbwoqjxgyczsyjkbglbb.supabase.co/functions/v1/marketplace-api/v1/payments/stripe/webhook` (derived from the API base in `docs/runbooks/marketplace-browser-auth.md` and the route in `router.mjs`). Confirm the exact path the Supabase gateway forwards (**unverified**).
- [ ] Register it in Stripe (test mode first) for only the event types the lifecycle handles: `checkout.session.completed`, `invoice.paid`, `invoice.payment_failed`, `customer.subscription.deleted`, `charge.refunded`. All others become `NOOP` but are still stored as events.
- [ ] Copy the endpoint's signing secret directly into the `STRIPE_WEBHOOK_SECRET` Edge Function secret. Do not write it down elsewhere. There is one signing secret per endpoint and per mode.
- [ ] Verify the invalid-signature path: a request with a bad or missing `stripe-signature` returns 400 `INVALID_PAYMENT_SIGNATURE` (`payment-events.mjs`, `router.test.mjs`). Verify that the raw body is not re-serialized (the router passes `request.text()`).
- [ ] Confirm that the Supabase gateway does not alter the body or require a JWT for this path (`verify_jwt=false` in `supabase/config.toml`; live behaviour **unverified**).

### Step 6. Test-mode end-to-end run (Eng, Human witnesses)

Use Stripe test mode and a disposable user, organization and offer. Clean up afterwards, as in `docs/runbooks/marketplace-supabase-production.md` item 10.

- [ ] Authenticated `POST /v1/checkout` with `offerId`, `successUrl`, `cancelUrl` returns a Stripe session URL (`checkout.mjs`). An inactive offer returns 404 `OFFER_NOT_AVAILABLE`. An unauthenticated call returns 401.
- [ ] Complete the test payment. Confirm one `payment_events` row, one `commerce_receipts` row, and `purchases.state='PAID'`.
- [ ] Replay the same event from Stripe. Confirm the response is the stored receipt, no second `payment_events`, receipt or entitlement row, and no second grant (idempotency).
- [ ] Replay a tampered body. Confirm 400 and no rows.
- [ ] Exercise `invoice.payment_failed`, `customer.subscription.deleted` and `charge.refunded` (partial and full) and confirm the resulting statuses match the policy decided in step 1 (gaps 6-8 are the most likely failure points).
- [ ] Record the Stripe event ids and database receipt ids as evidence. Do not record secrets.

### Step 7. Entitlement grant verification (Eng)

- [ ] After payment, the buyer's `GET /v1/library` lists the entitlement for exactly that product (`customer-library.mjs`).
- [ ] `GET /v1/products/{id}/versions/{version}/download?runtime=UNIVERSAL` returns a 60-second signed grant with matching SHA-256, per `docs/runbooks/marketplace-supabase-production.md` item 8. A second user and a second organization receive 403 (`ENTITLEMENT_REQUIRED`/cross-org isolation, `downloads.mjs`).
- [ ] Runtime restriction and version policy hold: a runtime not in `allowed_runtimes` and a version outside `version_policy` are denied (`marketplace/customer/entitlements.mjs`).
- [ ] After a full refund, the same download returns 403.
- [ ] Set the `ENTITLEMENT_ISOLATION` and `PAYMENT_RECONCILIATION` release gates to `PASS` only when this evidence exists (`marketplace/release/gates.mjs`). What reconciles payments against Stripe (a periodic comparison job) is **unverified**; no such code was found.

### Step 8. Refund and rollback path (Human decides, Eng executes)

- [ ] Refund path: issue refunds in the Stripe dashboard or API. The webhook then drives `charge.refunded`. Confirm that a full refund reaches `REVOKED` (gap 6). The refund approval process is **unverified**.
- [ ] Manual revoke: `admin.revoke` requires `actor` and `reason_code` (`lifecycle.mjs`), but there is no route yet (gap 9). Until one exists, a documented, audited SQL revoke is the only option, and it should itself be reviewed.
- [ ] Kill switch: redeploy the previously verified Edge Function version, which restores `commerceDisabled` and the 503 webhook (`docs/runbooks/marketplace-supabase-production.md`, "Rollback"). The static Library is unaffected. Also deactivate the offer (`offers.active=FALSE`) and disable or delete the Stripe webhook endpoint. Rotate the Stripe keys if exposure is suspected.
- [ ] Database: do not drop tables. Use backup/restore evidence or a reviewed compensating migration (same runbook). Recovery order is `CANON, MARKETPLACE_DB, ARTIFACTS, ENTITLEMENTS, CATALOG` (`marketplace/operations/backup-manifest.mjs`), and a manifest needs hashes and an audit high-water mark. Take and verify a manifest before enabling live keys.
- [ ] Stripe events delivered while rolled back would receive 503 and be retried by Stripe. Confirm the retry and replay behaviour after re-enabling (Stripe retry schedule is **unverified** here).

### Step 9. Monitoring (Eng)

- [ ] `marketplace/operations` and `apps/marketplace-api/src/observability` provide an in-memory metric registry (`metrics.mjs`) and audit helper (`audit.mjs`). Whether the Edge Function exports metrics or alerts anywhere is **unverified**; `index.ts` was not found to wire a metric sink for payments.
- [ ] Define and wire, at minimum: webhook 4xx/5xx rate, `INVALID_PAYMENT_SIGNATURE` count, events with `offer_ref` or `subject_ref` of null, events recorded with result `RECORDED` and no entitlement change, checkout failures, duplicate-event rate, refunds, and entitlement revocations.
- [ ] Watch Supabase Edge Function logs and the Stripe dashboard's webhook delivery view for the first 24 hours, with a named person on call (**unverified** staffing).
- [ ] Re-run `/v1/admin/readiness` (requires `MARKETPLACE_ADMIN`, `readiness.mjs`). It checks database, storage, auth and schema only. Add a payments check if wanted.
- [ ] Re-run the Supabase security and performance advisors after any new migration.

### Step 10. Go/no-go gate (Human)

All of the following must be true and linked to evidence. Any "no" or "unverified" means no-go.

- [ ] Step 1 approval record exists, is current, and names this listing.
- [ ] Gaps 1-10 are closed in merged, reviewed code, or each is explicitly risk-accepted by the approver in writing.
- [ ] The full README verification command passes with zero failures on the release commit, and both fixture verify commands exit 0. For a real release, use release and launch evidence generated for this release, not only `tests/fixtures/*/pass.json`.
- [ ] Test-mode end-to-end (step 6) and entitlement verification (step 7) are complete, with disposable data cleaned up.
- [ ] Webhook signature, idempotency, refund and rollback were each exercised (steps 5, 6, 8). A backup manifest is verified.
- [ ] Monitoring and on-call are in place (step 9).
- [ ] Live Stripe keys are set as secrets by reference only, and the live webhook endpoint and live price are registered, as the final action before enablement (steps 2, 4, 5).
- [ ] First live transaction: a single internal low-value purchase, refunded, then the offer is made public. The team reviews the receipts and decides go or hold.

## 3. Items that could not be verified from code

- Live Stripe account state, restricted-key permissions, tax and payout setup, webhook retry behaviour, and metadata propagation to non-checkout Stripe objects.
- What is currently stored as Supabase Edge Function secrets, and the deployed Edge Function version.
- How the existing FREE offers were activated, and any process that sets `offers.active`.
- Any form of Human Authority "paid launch" approval record. The code has only a publication-scoped grant.
- The exact forwarded webhook URL path through the Supabase gateway.
- Payment reconciliation against Stripe, metric export or alerting, on-call arrangements, and secret rotation tooling.
