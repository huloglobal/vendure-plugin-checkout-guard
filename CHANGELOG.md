# Changelog

All notable changes to `@huloglobal/vendure-plugin-checkout-guard` are
documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project
adheres to [semantic versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.2] — 2026-12-14

### Fixed
- **MySQL 8.** The two indexes the plugin adds to Vendure's `payment` table at start-up (`idx_cg_payment_txn`, `idx_cg_payment_state_method`) used `CREATE INDEX IF NOT EXISTS`, which MySQL 8 rejects, so they were never made there. Licence SDK 0.16.1 turns that into an `information_schema` check and a plain `CREATE INDEX`. Nothing changes on MariaDB or PostgreSQL.
- Needs `@huloglobal/vendure-licence-sdk` 0.16.1 or later (MySQL 8 support; ids as numbers on PostgreSQL).

### Changed
- Checked on MySQL 8.4, MariaDB 12 and PostgreSQL 17: the full end-to-end suite passes on each, as a fresh install and as an upgrade from 0.6.1 and 0.3.1.

## [0.6.1] — 2026-12-10

### Security
- Mutation rate limiter: a `#` inside a GraphQL string literal is no longer treated as a comment, which let a following `addPaymentToOrder` or `createStripePaymentIntent` on the same line escape the per-IP rate limit and card-testing block.

## [0.6.0] — 2026-12-04

### Changed
- Update and security notices now come from the HULO licence server and only for installs with a valid licence key or an active evaluation (the request sends the plugin name, its version and the key or evaluation token; nothing about the shop's customers). Installs without one see no update banner, and the one-click "Update now" says to use npm or yarn instead. Installing any version from npm is unaffected.
- The admin shows a security banner when the installed version is affected by a published HULO security advisory, naming the advisory and the fixed version.
- Licence notices: `LICENSE` now states plainly that the AGPL-3.0 applies to this package however it was obtained (GitHub or npm), with no separate licence for the npm build, and explains section 13 for modified versions used over a network; SPDX and copyright headers in every source file; README "Licence and source code" section.

### Added
- The admin page shows a "source code" link to this exact version on GitHub (AGPL section 13) and a support line: support is for licensed customers, quoting the licence key or order number.
- Requires @huloglobal/vendure-licence-sdk ^0.16.0.

## [0.5.2] — 2026-12-02

### Changed
- **The 14-day evaluation can no longer be reset.** It now belongs to the shop, not the machine: the
  plugin reports its `publicBaseUrl` host and the HULO licence server keeps one evaluation per site
  (localhost and private hosts are keyed on the install's public address network). A reinstall, a
  new database or a new container hostname picks up the original evaluation; once it has ended it
  stays ended. Days left come from a signed answer counted on a monotonic clock, so changing the
  system clock or blocking the licence server can't extend it. Licensed installs are unaffected.
- Requires `@huloglobal/vendure-licence-sdk` ^0.15.8.

## [0.5.1] — 2026-11-18

### Fixed
- Card-testing gate: storefront-reported `exception` (a site error) and `intent_create_failed` (the gate's own refusal) no longer count as failed payments. One checkout glitch could lock a genuine buyer out of their order, and every retry then fed the block.

## [0.5.0] — 2026-11-16

Improvement round. **Nothing changes by default**: the e-mail look is new and optional, the subjects, recipients
and timing of every e-mail are the same as in 0.4.0, and the customer e-mails stay off until
`bankTransfer.emails` is switched on.

### Changed
- **Customer e-mails redesigned.** The bank-transfer reminder and expiry notice use one clean layout: a 600px card
  with your logo or store name over an accent bar, an amber "Complete your bank transfer" box with the order's
  own bank details (account name, sort code, account number, IBAN and BIC when set), the payment reference in
  monospace, the amount and the pay-by date, a button to Stripe's payment instructions for Stripe bank transfers,
  "Kind regards" with your store name and support address, and your footer line. Both now have a plain-text part.
- **Ops alert e-mails** use the compact version of the same layout and gain a plain-text part (they were HTML
  only). Subjects are unchanged, so mail filters keep working.

### Added
- `email` option and *Settings → E-mail appearance*: store name, accent colour (default `#155dfc`), logo URL and
  width, support e-mail, storefront URL, footer or legal line. Validated (hex colour, https URLs, e-mail address,
  no markup).
- `GET /checkout-guard/email-preview?kind=reminder|expired|alert` (admin, ReadOrder): a sample of each e-mail
  with the saved look, served with a script-free Content-Security-Policy; `&format=text` for the plain-text part.
  Preview buttons on the Settings tab.

### Fixed
- Two overlapping bank-transfer sweeps could both publish the reminder for the same payment, so a customer could
  get the reminder e-mail twice. The reminder is now claimed with a conditional update and only the run that
  claims it publishes `BankTransferReminderEvent`.
- e2e: the expiry test waits for the EventBus subscriber that records `bank_expired` instead of racing it.

### Dependencies
- Dev ranges raised to the current minor/patch releases: `@nestjs/common` / `@nestjs/core` ^12.5.0,
  `@nestjs/schedule` ^12.0.4, `@types/node` ^20.19.43, `@types/nodemailer` ^6.4.24, `mysql2` ^3.24.6,
  `nodemailer` ^6.10.1, `typescript` ^5.9.3, `vitest` ^2.1.9. Majors held back: nodemailer 10, TypeScript 7,
  vitest 5 (the monorepo harness pins 2.1.9), `@types/node` 26, `@types/nodemailer` 8, TypeORM 1.x (Vendure 3
  uses 0.3). Peer ranges unchanged (`@vendure/core >=3.5.0 <4.0.0`).

## [0.4.0] — 2026-11-13

Parity with HULO Checkout Guard for WordPress. **Nothing changes by default for a licensed install**: every new
guard and every new premium extra is off until it is switched on in the plugin options or the new Settings form,
and Stripe bank transfers, holds, the card-testing gate and the rate limits behave exactly as in 0.3.1 with the
same options. On the free tier the tier changes below apply.

### Changed (tiers)
- **The Stripe hold list with capture and release is free.** The webhook records holds on every tier (it used to
  answer 503 without a licence so Stripe retried for days), the Holds tab lists them and *Capture* / *Cancel hold*
  work without a licence (no more 402). Auto-capture below `autoCaptureBelowMinor` and the safety capture stay
  premium: on the free tier a hold waits for you.
- **The decline log is free.** `payment_intent.payment_failed` webhooks are recorded as `failed` events on every
  tier, so the card-testing gate's per-order cap works without a licence. Orphans, amount drift and expired holds
  stay premium.
- **The weekly report and the set-up checklist are premium.** Without a licence or the evaluation the report is
  not sent (`send-test` and `preview` answer 402) and `/checkout-guard/setup` returns no items; a lapsed licence
  stops them and keeps their settings. The dashboard widget stays free.
- `PREMIUM_FEATURES` lists what a licence adds now: auto/safety capture, HULO Payments holds, bank-transfer
  expiry/reminders/e-mails, reconciliation (orphans and amount drift), the drift guard, ops alerts, the weekly
  report and checklist.

### Added (free)
- **Admin-editable settings** (*Checkout Guard → Settings*, `GET/POST /checkout-guard/admin-settings`, `POST
  …/reset`): rate limits and their store, the card-testing gate, the login guard, the `orderByCode` limit,
  bank-transfer days and e-mails, safety-capture days, auto-capture threshold, reconciliation and hold sources.
  The `init()` options stay the defaults; saved values (validated, one JSON value in `hulo_plugin_prefs`)
  override them on every process within a minute; *Reset to code defaults* removes them. Saving needs
  `UpdateSettings`. `adminSettings: false` makes the form read-only and ignores saved values.
- **Login guard** (opt-in, `loginGuard`): failed Admin and/or Shop API `login` / `authenticate` attempts are
  counted per client connection; past `maxFailures` in `windowMinutes` further logins from it are refused
  (`RATE_LIMITED`) until the window ends, even with the right password. Lockouts are listed as blocked and raise
  `security.login_lockout`.
- **Shared limiter state** (opt-in, `rateLimits.store`): `database` (fixed windows in the new `cg_rate` table) or
  `cache` (Vendure's `CacheService`, Redis when configured) instead of per-process memory (still the default). A
  failing store falls back to memory for that request.
- **Blocked connections** (`GET /checkout-guard/blocked`, `POST …/blocked/unblock`): card-testing blocks are
  recorded in the new `cg_ip_block` table and listed; *Unblock* lifts a block or a login lockout and failures
  before it stop counting. With a shared limiter store every process and a restart enforce stored blocks; with
  the default memory store a restart still clears them, as in 0.3.
- **Client IP on the order** (opt-in, `orderClientIp`): Order custom field `cgClientIp` (or a field the host
  already has, `{ fieldName }`) written from the Shop API request at ArrangingPayment. Webhook declines of such an
  order carry the IP, so the per-IP card-testing gate trips on them too. Needs `customFieldsCgclientip
  varchar(64) NULL` when `synchronize` is off.
- **Automatic per-order card-testing gate** (opt-in, `cardTesting.autoOrderGate`): `createStripePaymentIntent`
  and card `addPaymentToOrder` on an order past `maxFailedPerOrder` are refused without the host's Stripe hook;
  bank-transfer payments are never refused.
- **`orderByCode` lookup limit** (opt-in, `orderLookup`): Shop API lookups per connection.

### Added (premium)
- **Bank-transfer reminder and expiry e-mails** (opt-in, `bankTransfer.emails`): sent to the customer from the
  existing reminder and expiry events, with the account details, through the ops SMTP settings. Off by default
  so hosts that already mail from the events are not doubled up.
- **HULO Payments for Vendure holds** (opt-in, `holds.huloPayments`): manual-capture `hulo-*` payments join the
  hold list with capture and release; `holds.huloPaymentsSafetyCapture` adds them to the safety capture. Soft
  dependency: matched by handler code, nothing imported.
- **Reconciliation amount-drift flag** (opt-in, `reconciliation.amountDrift`): known PaymentIntents whose Stripe
  amount differs from the Vendure payment are logged once as `amount_drift` and alerted once per run.

### Fixed
- The admin page, the boot message and the README describe the tiers as the code applies them; the README's
  licence section says AGPL-3.0-only, matching `package.json` and `LICENSE`.
- The README no longer says every decline is recorded with its IP: webhook declines carry one only with
  `orderClientIp`, and orphans never do.

### Database
- New tables `cg_rate` and `cg_ip_block` (created on boot, MariaDB/MySQL/PostgreSQL through the SDK dialect).
  No change to existing tables; `customFieldsCgclientip` only with `orderClientIp`.

## [0.3.1] — 2026-11-13

### Security
- **Admin REST routes refuse a Shop-API session on Vendure 3.8+.** Vendure 3.8 binds every session to the
  API it was created on and refuses Shop-API sessions on the Admin API (GHSA-5fpx-9m35-w745), but it does not
  check REST routes added by plugins: an administrator's storefront session still carried their admin
  permissions into the Checkout Guard admin REST routes (bank transfers, Stripe holds, observability, licence). Those routes now also require a session created on the Admin API
  (`isAdminApiSession` from the licence SDK 0.15.6, the same rule as Vendure's own AuthGuard). The admin UI
  is unaffected; administrators logged in before the 3.8 upgrade log in again once, as Vendure already
  requires. No change on Vendure 3.5 to 3.7.

### Compatibility
- **Tested with Vendure 3.8.2** (NestJS 12, `@nestjs/graphql` 14, Apollo Server 5), as well as 3.5 to 3.7.
  The peer range stays `@vendure/core >=3.5.0 <4.0.0`; nothing here needs 3.8.
- Requires `@huloglobal/vendure-licence-sdk` ^0.15.6.

## [0.3.0] — 2026-11-06

### Added
- **Stripe bank transfers** (opt-in: `bankTransfer: { stripe: { enabled: true } }`). Bank-transfer orders in GBP get a Stripe virtual account (sort code `12-34-56` and account number) and Stripe's reference instead of your account details, and settle by themselves: Stripe matches the incoming Faster Payment or BACS credit, `payment_intent.succeeded` reaches `/checkout-guard/stripe-webhook`, and the order's Authorized bank-transfer payment is settled under a row lock in the order's own channel, so the order moves to `PaymentSettled` as if an admin had clicked *Mark received*. The details travel in `metadata.public` under the existing field names (`accountName`, `sortCode`, `accountNumber`, `reference`, `payBy`, `instructions`), plus `provider: 'stripe'` and `hostedInstructionsUrl`, so storefronts and e-mails need no change to show them; the PaymentIntent id stays in the admin-only metadata. The Stripe secret key is the channel's Stripe payment method `apiKey`, as for holds, preferring the method that belongs to that channel alone (the default channel also sees other channels' methods); the choice is logged once per channel.
- **Whose Stripe customer.** Stripe applies a customer's cash balance to a new PaymentIntent at once, so an existing Stripe customer is reused only when the checkout is signed in as the order's (registered) customer, and only the one this plugin created for that customer and user (`cg_vendure_customer_id` and `cg_vendure_user_id` metadata). Every other checkout, guests included, gets a Stripe customer of its own for that order, so typing someone's e-mail address can never spend their balance; a balance applied to such an order anyway is refused (static details, alert).
- **Sweep fallback** for missed webhooks: every ten minutes (worker, under the bank-transfer sweep lock, never longer than three minutes a run) the plugin asks Stripe about each open Stripe transfer of an order still awaiting payment, newest first and at most once per ten minutes per payment, and settles those that have succeeded. A part-paid transfer stays open, the log shows the `amount_remaining`, and `metadata.public.amountMinor` is lowered to what is still due. Before the expiry sweep expires a Stripe transfer it checks with Stripe: a paid one is settled instead, one Stripe cannot be asked about is left for the next pass (alerted once it is a day overdue), and one Stripe says is not on that account is expired as usual.
- **Cancelling** an unpaid Stripe transfer (expiry, *Checkout Guard → Bank transfers*, Vendure's *Cancel payment*, and Vendure's *Cancel order*, which leaves payments alone, so the plugin cancels the open transfer of a cancelled order itself) cancels its PaymentIntent at Stripe, best effort. A part payment the cancel returns to the customer's cash balance is alerted on every path.
- **Settling by hand** (*Mark received*, Vendure's *Settle payment*) cancels the PaymentIntent too, unless Stripe has the money, in which case it counts as Stripe's settlement; a later Stripe receipt for a payment settled by hand is alerted as a possible double payment.
- `customer_cash_balance_transaction.created` events: money left in the cash balance of a Stripe customer this plugin created (a transfer after the order was cancelled or expired, an overpayment) is alerted, once per amount, for a refund.
- `currencies` (default `['GBP']`), `euCountry` for EUR (`eu_bank_transfer`, IBAN and BIC; `BE`, `DE`, `FR`, `IE` or `NL`) and `instructions` options; `provider` and `paymentIntentId` on the *Bank transfers* list rows; ops events `bank.stripe_fallback`, `bank.stripe_cancel_failed`, `bank.stripe_unsettled`, `bank.stripe_partially_funded` and `bank.stripe_check_failed`, delivered on every tier.

### Notes
- Checkout never fails because of Stripe: with no key, an API error, no answer within 15 seconds, a refused currency or a reply without instructions, the order gets the payment method's own details as before, a warning is logged and `bank.stripe_fallback` is raised. When the PaymentIntent request itself got no answer, the plugin looks for that order's intent 30 seconds and 5 minutes later and cancels it if no payment carries it.
- A second `addPaymentToOrder` for the same checkout (a double click) is refused while the first one is creating the intent: the handler locks the order row first. Two payments carrying one intent are never both settled.
- The Stripe calls (normally two, at most 15 seconds) run inside Vendure's `addPaymentToOrder` transaction, as any payment handler's do.
- Hosts that enable it must set `StripePlugin.init({ skipPaymentIntentsWithoutExpectedMetadata: true })`: these PaymentIntents carry only `cg_*` metadata, and Vendure's own Stripe webhook otherwise throws on them and Stripe retries it for days. Keep bank transfers out of the card flow (`excluded_payment_method_types: ['customer_balance']` in `paymentIntentCreateParams`), and add `payment_intent.succeeded`, `payment_intent.partially_funded` and `customer_cash_balance_transaction.created` to every endpoint that targets `/checkout-guard/stripe-webhook`. In this mode an event its channel's secret cannot verify is checked against the other configured secrets (one URL, several Stripe accounts), and while premium is locked the hold module acknowledges events about payments that are not holds.
- Off by default. Without `bankTransfer.stripe.enabled` the handler, the sweeps and the webhook behave exactly as in 0.2.9, the new ten-minute job does nothing, and every webhook event without `cg_bank_transfer` metadata is handled as before.

## [0.2.9] — 2026-11-05

### Fixed
- **Ops e-mails failed when the mail server was slow to greet.** The SMTP transport for ops e-mails allowed 5 seconds to connect and 5 seconds for the server's greeting. A mail server may hold its greeting while it checks the sending host's reverse DNS (Gmail has taken just over 5 seconds), so alert e-mails and the weekly report failed with "Greeting never received". Connecting and the greeting now get 30 seconds each, and a whole send may take 60 seconds instead of 12. The socket idle timeout is 45 seconds instead of 10. It also runs while the server has not greeted yet, so it is longer than the greeting timeout, and a server that never greets is still reported as "Greeting never received" rather than a bare "Timeout". Chat and webhook alerts were not affected.

## [0.2.8] — 2026-11-05

### Package metadata
- The `license` field is now `AGPL-3.0-only`, matching `LICENSE`, which grants the GNU Affero
  General Public License version 3 (it said `AGPL-3.0-or-later`). Published npm builds remain under the
  separate commercial licence described in `LICENSE`. No code changes.

## [0.2.7] — 2026-11-04

### Fixed
- **PostgreSQL.** The plugin now requires licence SDK `^0.15.4`. With 0.15.3 or older on Postgres, the first weekly report was skipped (it started a week late), and the retention job logged 2 rows removed per table whatever it removed. MySQL and MariaDB were not affected.
- **PostgreSQL: a licence key activated in the admin is now stored.** The plugin's licence store left out the conflict column that the Postgres upsert needs, so saving a key failed. Pasting a key into the admin applied it, answered with a server error and did not store it, so the plugin was unlicensed again after a restart. A key bought from the admin, which installs itself, was not stored either. MySQL and MariaDB were not affected.

### Package metadata
- `homepage` is now the product page, https://huloglobal.com/vendure-plugins/checkout-guard/, instead of the GitHub repository.
- A shorter `description` that npm shows in full (npm cuts descriptions at 255 characters); keywords add `rate-limiting` and `card-testing`.

## [0.2.6] — 2026-11-04

### Documentation
- The README now shows the plugin logo, hosted on huloglobal.com so it displays on npm and GitHub alike, linking to the product page. No code changes.

## [0.2.5] — 2026-11-03

### Security
- **Rate limits and the card-testing gate could be sidestepped through the GraphQL document.**
  A request was charged one token per limited mutation *name*, however many
  times the document called it, so `a: applyCouponCode(…) b: applyCouponCode(…) …`
  tried dozens of coupon codes (or payment calls) for the price of one, and a
  batched body did the same. Every aliased call and every batched operation now
  spends its own token; a single request with more calls than the bucket holds
  is refused outright.
- **Automatic Persisted Queries bypassed the limits entirely.** Apollo serves a
  registered document from its hash alone (`{ extensions: { persistedQuery } }`,
  no `query`), and the middleware had nothing to inspect. The middleware now
  learns each hash from the request that registers it (the hash must match the
  document) and charges replays like the document itself; a hash it has never
  seen is answered with Apollo's own `PersistedQueryNotFound`, so APQ clients
  simply resend the document. No configuration change.

### Changed
- An operation named after the field it calls (`mutation applyCouponCode { applyCouponCode(…) }`)
  is counted once, not twice.

## [0.2.4] — 2026-10-28

### Changed
- Every install now gets a 14-day evaluation with all features on and no card (granted by the HULO licence server). The licence banner's buttons read **Subscribe**: during the evaluation the first charge falls on the day it ends, so there is no second free trial.

## [0.2.3] — 2026-10-15

### Fixed
- Test expectations for the 0.2.2 channel change (0.2.2 is deprecated on npm; same runtime code).

## [0.2.2] — 2026-10-15

### Fixed
- An order's channel was resolved as the *lowest* channel id it belongs to.
  Every order also belongs to the default channel, so on multi-channel stores
  client-side declines and bank-transfer rows were attributed to the default
  channel. The highest channel id (the storefront's own) is used now.

## [0.2.1] — 2026-10-15

### Added
- **Card-testing gate** (free tier, on by default). Carders run stolen cards
  through the cheapest product until one works; Radar declines them but every
  attempt still mints a PaymentIntent and shares the rate-limit buckets with
  real shoppers. The gate reads the plugin's own failed/client-declined
  records: once an IP has `maxFailedPerIp` (4) failures in `windowMinutes`
  (60) the payment mutations (`createStripePaymentIntent`, `addPaymentToOrder`)
  answer `429 card_testing_blocked` for `blockMinutes` (720), and
  `CheckoutGuardService.cardTestingVerdict({ orderCode, ip })` lets the host's
  `paymentIntentCreateParams` hook refuse a new intent once an order has
  `maxFailedPerOrder` (3) failures. Ops event `payment.card_testing` (once per
  IP per block), counter `card_testing_block`, stat `cardTestingBlocked`.
  Configure or disable with the `cardTesting` option.

### Fixed
- The mutation rate limiter only recognised `name(` — argument-less mutations
  such as Vendure's `createStripePaymentIntent` were never limited. Names now
  match as whole words, with string literals blanked first so a name inside an
  argument value still does not count.
- `countRecentFailuresForOrder()` added next to `countRecentFailures()`.

## [0.2.0] — 2026-10-11

Merchant engagement release. Two small tables (`cg_counter`, and the shared
`hulo_plugin_prefs`) are created on boot; nothing to migrate. Requires
`@huloglobal/vendure-licence-sdk` 0.15.

### Added
- **Weekly report.** Monday 08:00 (server-local) e-mail from the worker with
  the week's holds placed / captured / released, held value, bank transfers
  confirmed, rate-limited requests, denied order lookups and orphaned
  charges — each with the previous week for comparison — plus the next open
  set-up step and, on trial/free, what a licence adds. Sent through the ops
  SMTP settings (`SMTP_*`), falling back to the SDK env transport. Recipient
  defaults to `ops.adminEmail`, then the licence customer, then the trial
  reminder address. `GET|POST /checkout-guard/digest/settings`,
  `POST /digest/send-test`, `GET /digest/preview`, and a *Weekly report* card
  in the Settings tab (toggle, recipient, last/next, Send me a test, Preview).
- **Set-up checklist** on the Overview tab (`GET /checkout-guard/setup`):
  Stripe webhook secret, `stripe-hold` method, `bank-transfer` method,
  trusted client IP (secret header or `trustedProxies`), ops channel — real
  checks, with links to the fix. Hideable once complete; reappears if a check
  regresses. Replaces the static checklist in Settings.
- **Dashboard widget** (`registerDashboardWidget`, *Dashboard → Add widget →
  Checkout Guard*): three 7-day headline figures, the licence notice and a
  link to the page. `GET /checkout-guard/widget`.
- **Usage counters.** `cg_counter` (day, name, n) records Shop API rate-limit
  rejections and session-bound `orderByCode` refusals (fire-and-forget,
  buffered, one upsert per counter every two seconds). New Overview tiles
  *Held value (30d)*, *Rate-limit rejections (7d)* and *Denied order lookups
  (7d)*; `summary` gains a `usage` block.
- **Usage stats to the licence server.** `holdsPlaced`, `holdsCaptured`,
  `holdsCancelled`, `heldValuePence`, `bankTransfersConfirmed`,
  `rateLimitRejections`, `orderAccessDenied`, `orphansFound` (last 30 days,
  numbers only) ride on the daily heartbeat and evaluation pings — licensed
  installs keep reporting after purchase.
- **Licence banner.** `meta` now carries `notice` (trial / key / evaluation
  lifecycle sentence, shown as an amber strip), `premiumFeatures`,
  `recentStats` ("So far: £… held on customers' cards · …") and `buyUrl`.
  The trial banner gains "Email me before it ends" (wired to the existing
  `eval/remind-me`; the address is remembered as the report's fallback
  recipient). Every 402 and `licence_required` / `premium-feature` error in
  the admin now reads "… needs a licence — start the free trial or activate a
  key at the top of this page."

### Changed
- `402` bodies from the hold capture/cancel endpoints include `buyUrl`.
- Retention cron also prunes `cg_counter` after 400 days.
- `ReconciliationService` and `ObservabilityService` accept the new
  `CounterService`; `OpsAlertService` exposes `sendMail()`, `hasSmtp()` and
  `adminEmail()`.
- **Heartbeat reports the key in force.** The daily ping now reads the
  active licence through `licenceKeyProvider`, so a key activated from the
  admin, installed by the purchase claim or restored at boot is reported
  under its own jti instead of "unlicensed" (the licence server dropped the
  usage stats for those installs before).
- Licence SDK dependency raised to `^0.15.1`.

## [0.1.4] — 2026-09-28

Follow-up to the 0.1.3 audit. No schema changes; nothing to migrate.

### Changed
- **Client-IP trust model.** `trustedClientIp.trustedProxies` (IPv4/IPv6
  addresses or CIDRs) names the proxies in front of the API.
  `x-forwarded-for` is now only consulted when the TCP peer is one of them,
  and the client address is the right-most entry that is not itself a
  trusted proxy — a browser can no longer inject an address into the rate
  limiter, funnel or decline log. Without `trustedProxies` the header is
  ignored and `req.ip` (your `apiOptions.trustProxy` setting) or the socket
  is used. `trustCloudflareHeader` now defaults to `false` unless
  `trustedProxies` is set or it is enabled explicitly; with `trustedProxies`
  it is only read from a trusted peer. The secret-header path
  (`x-real-client-ip` + `x-checkout-guard-proxy`) is unchanged and still
  wins. Invalid `trustedProxies` entries fail at boot. The effective values
  are shown in the Settings tab. **Hosts that relied on the first
  `x-forwarded-for` entry without `trustProxy` should set `trustedProxies`.**
- **Auto-capture off the row lock.** A below-threshold hold is now captured
  after the recording transaction commits (same result, same alerts); the
  Stripe capture call no longer runs while `SELECT … FOR UPDATE` is held on
  the order row. If the capture fails the hold stays Authorized and a
  `hold.capture_failed` alert is raised instead of rolling the hold back.
- **Live intent check before recording a hold.** Before
  `amount_capturable_updated` adds a payment, the PaymentIntent is retrieved
  from Stripe (outside the transaction). `requires_capture` proceeds as
  before; `succeeded` is recorded and settled immediately (captured in the
  dashboard before the event was delivered); `canceled` is logged as a
  `hold_expired` payment event with a `hold.expired` alert and no payment is
  added; any other status is ignored. A redelivered event is de-duplicated
  before the Stripe call. When the channel has no Stripe key or Stripe is
  unreachable the signed event payload is used as before.
- **Admin UI.** Effective settings are cached after the first load (only
  Refresh re-fetches them) and every HTTP/modal subscription is torn down
  when the page is left.

### Added
- Unit tests for `StripeHoldService` (webhook flow, dedupe, channel/order
  errors, transition failure, premium lock, capture/cancel state mapping,
  safety capture), `BankTransferService` (channel-scoped listing, mark
  received / cancel incl. stale-under-lock, sweep expire + remind, stranded
  repair) and `ReconciliationService.runOnce` (orphan rows, second-run
  dedupe, single alert, persisted last run) on lightweight fakes — no
  database.
- Postgres corpus test (`src/__tests__/pg-corpus.test.ts`, runs when
  `HULO_PG_URL` is set): extracts every SQL template literal, translates it
  through the dialect adapter and executes it against PostgreSQL 17 with
  quoted-camelCase stand-ins for the Vendure tables. 37/37 statements pass.
- `parseCidr`, `isTrustedProxy`, `clientIpFromForwardedFor`, `ipToBigInt`
  are exported for hosts that want the same matcher.

## [0.1.3] — 2026-09-28

Reliability and performance pass — no new features. One small table
(`checkout_guard_state`) and two best-effort indexes on `payment` are
created on boot; nothing to migrate.

### Fixed
- **Bank transfer settle/cancel race.** "Mark as received" (server) and the
  expiry sweep (worker) now settle or cancel under a `SELECT … FOR UPDATE`
  with the payment state re-read inside the transaction, so a paid order can
  no longer be cancelled by an overlapping sweep. The sweep also takes a
  cross-process lock, records `expiredAt` before it cancels, and the
  stranded-order repair only touches orders the sweep itself expired.
- **Stripe hold capture/cancel race.** The hourly safety capture, a
  `payment_intent.succeeded` webhook and an admin click can overlap: capture
  and release now lock the payment row and re-check its state; a hold that
  is already Settled/Cancelled reports success to non-admin callers instead
  of raising a `capture_failed` alert.
- **Postgres.** Every raw query that touches a Vendure table quotes its
  camelCase columns (`transactionId`, `createdAt`, `orderId`, `channelId`,
  `currencyCode`, `emailAddress`, `customerId`), which Postgres otherwise
  folds to lowercase. Bank-transfer listing and sweep, orphan and hold KPIs,
  `findOrderByCode` and reconciliation's known-intent set were silently
  empty on Postgres hosts before.
- **Ops alerts never hold a Stripe webhook.** Alerts from the hold path are
  fire-and-forget; one pooled SMTP transport with 5 s connect / 10 s socket
  timeouts and a 12 s send cap replaces a fresh transport per e-mail;
  `hold.webhook_error` is delivered even when premium is locked and is also
  logged at error level; chat webhooks now treat non-2xx as a failure.
- **Rate limiter.** GraphQL comments are stripped before the mutation
  matcher runs (`applyCouponCode # x\n(` was invisible to it); IPv6 clients
  are bucketed per /64.
- **Channel scoping.** Admins working in a non-default channel only see and
  act on that channel's bank transfers, payment events, KPIs and funnel.
- **Amount drift** is evaluated only once the order has left the payment
  phase, so multi-payment checkouts are not reported as underpaid.
- **Permissions.** Self-update, licence activate and deactivate require
  SuperAdmin (they were reachable with `UpdateOrder`). `paymentId` route
  params are validated. Purchase-link failures no longer echo upstream
  error text; the evaluation reminder validates the e-mail and times out
  after 8 s. `webhookSecretConfigured` also honours the
  `STRIPE_CG_WEBHOOK_SECRET*` environment variables.
- Tracking rows are inserted with `INSERT IGNORE` (no duplicate-key 500
  after a concurrent settle).

### Changed
- **Funnel summary is aggregated in SQL** (`GROUP BY step` with
  `COUNT(DISTINCT …)`) instead of loading every beacon in the window into
  Node; `summariseFunnelCounts` exposes the same pure summary from counts.
- **Retention cron** (worker, 03:20): funnel beacons 90 days, `failed` and
  `client_declined` events 180 days, all other payment events 400 days.
  Both tables grew without bound before.
- **Reconciliation** takes a cross-process lock (admin "Run now" vs the
  04:10 worker run), persists its last result in `checkout_guard_state` so
  the dashboard shows it whichever process ran it, reads known intents in
  one query and de-duplicates orphans in batches of 500 instead of one
  `SELECT` per intent.
- Best-effort indexes `idx_cg_payment_txn (transactionId)` and
  `idx_cg_payment_state_method (state, method)` on Vendure's `payment`
  table (skipped silently where the host cannot create them).
- Payment-method lookups are cached for 30 s (bank-transfer codes, Stripe
  keys) and handler-code `LIKE` patterns are escaped rather than stripped.
- Admin UI: OnPush change detection, `trackBy` on every table, cached
  currency formatters, and the overview fetches 8 recent events instead of
  200.

## [0.1.2] — 2026-09-18

### Changed
- **Vendure plugin directory readiness.** The plugin class, every service and the bank-transfer events carry `@category` JSDoc tags (Plugin / Services / Events); the runtime `compatibility` declaration now matches the tested range `>=3.5.0 <4.0.0` instead of `^3.0.0`.
- **README:** npm, download, Vendure and database badges, a four-step *Quick start* at the top (including the admin-UI compile step) and a *Compatibility* section. No functional changes.

## [0.1.1] — 2026-09-11

### Fixed
- **Admin capture / release of a hold on a non-default channel** used the admin request's channel, where the channel's `stripe-hold` method does not exist (`error.payment-method-not-found`). Both now act in the order's own channel, like the cron and webhook paths.
- **Webhook responses:** an unexpected error while recording a hold, or a locked premium tier, now answers 5xx so Stripe retries the delivery instead of the hold being lost; an ops alert (at most hourly) explains the locked case.
- **Duplicate webhook deliveries** for one PaymentIntent are serialised (in-process mutex plus a row lock on the order), so two Authorized payments can no longer be attached to one intent.
- Ops fan-out (Slack / webhooks / SMTP) no longer runs inside the webhook's database transaction.
- Capture / cancel idempotency keys carry a minute bucket, so a failed capture is not replayed as the same error for 24 hours.
- Safety capture releases (never charges) a hold whose order was cancelled.
- Bank-transfer sweep finishes cancelling orders that a failed `cancelOrder` left in PaymentAuthorized with a cancelled payment (`repaired` in the sweep result).
- Admin UI: the Bank transfers, Holds and Funnel tabs read the fields the server actually sends.
- Overview KPIs count holds and transfers by the handler behind each channel's payment method, not by a guessed method code.
- Shop API rate limiter: multipart (file-upload) GraphQL requests are limited too.
- `trustedClientIp.trustCloudflareHeader` (default true) lets deployments reachable without Cloudflare ignore `cf-connecting-ip`.

## [0.1.0] — 2026-09-11

### Added
- **Stripe holds.** A `stripe-hold` payment handler and a signed webhook (`POST /checkout-guard/stripe-webhook`) for `payment_intent.amount_capturable_updated`, so a manual-capture PaymentIntent becomes an *Authorized* Vendure payment and the order is placed (`PaymentAuthorized`). Capture and cancel from the admin (`/checkout-guard/holds`), a safety capture before Stripe's seven-day authorisation window closes, `payment_intent.payment_failed` recorded as a payment event. Per-channel webhook secrets via `STRIPE_CG_WEBHOOK_SECRET_<CHANNELCODE>`.
- **Bank transfer.** A `bank-transfer` payment handler whose account details travel in the payment's public metadata (storefronts render them, nothing hard-coded), an eligibility checker (min / max amount, guests, customer groups), auto-expiry of unpaid orders after N days with a reminder event before that, and admin *received* / *cancel* actions.
- **Guards.** `SessionBoundOrderByCodeAccessStrategy` (anonymous `orderByCode` only from the session that placed the order, via the `cgSessionHash` Order custom field), a trusted client-IP middleware (`x-real-client-ip` honoured only with the `x-checkout-guard-proxy` secret header) with `getClientIp()`, and token-bucket rate limits on Shop API mutations (`applyCouponCode`, `addPaymentToOrder`, `createStripePaymentIntent`, `transitionOrderToState`).
- **Observability.** A payment-event log (webhook failures, storefront-reported declines, orphaned charges, amount drift, expired holds and transfers), `POST /checkout-guard/client-decline`, nightly Stripe ↔ Vendure reconciliation per channel, an amount-drift guard on settlement, checkout funnel events (`POST /checkout-guard/funnel`) with a per-step summary, and ops alerts to Slack, Discord, Teams, Telegram, a signed webhook and email.
- **Admin dashboard** at *Sales → Checkout Guard*: Overview, Holds, Bank transfers, Payment events, Funnel, Settings, plus the Licence & billing card (14-day card-backed trial, buy from the admin, Stripe billing portal).
- Free tier: session-bound order lookup, trusted client IP, rate limits, funnel events, the bank-transfer handler and checker, dashboard. Premium: Stripe holds, bank-transfer expiry and reminders, failed-payment recording, reconciliation, drift guard, ops alerts.
