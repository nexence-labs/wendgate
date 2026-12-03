# Moving a Laravel app from Lemon Squeezy to Polar before 31 March 2027

Published by Nexence.

Sources checked 1 December 2026 (Africa/Johannesburg), with a Lemon Squeezy Migration Hub re-check on 2 December 2026, around 11:05 (Africa/Johannesburg). Every vendor claim below links to its source; steps marked Recommended practice are our advice. This is not legal, tax or accounting advice.

The Wendgate open-source package is not available yet. This checklist is the public starting point.

**Re-checked 2 December 2026, around 11:05 (Africa/Johannesburg).** Official Lemon Squeezy docs still describe the Migration Hub in the future tense (“will be available” / “we’ll launch” on 2 December 2026, and “we’ll email you when it’s ready”), and only as a move to Stripe Managed Payments. Polar is not named; other destinations remain “another provider.” The page at `app.lemonsqueezy.com/migration` redirects to sign-in, so the Hub is not publicly confirmed live. The shutdown date is still 31 March 2027 and will not be extended. Stripe’s Managed Payments country list is unchanged; South Africa is still not eligible. ([migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq); [goodbye post](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy); [Stripe: Managed Payments eligibility](https://docs.stripe.com/payments/managed-payments/eligibility))

## Contents

- [1. Key dates](#1-key-dates)
- [2. Two different migration paths](#2-two-different-migration-paths)
- [3. What Lemon Squeezy’s migration tooling does](#3-what-lemon-squeezys-migration-tooling-does)
- [4. Export customers, products and subscriptions](#4-export-customers-products-and-subscriptions)
- [5. Polar import, and what carries over](#5-polar-import-and-what-carries-over)
- [6. Webhooks, and swapping `lemonsqueezy/laravel` for a Polar package](#6-webhooks-and-swapping-lemonsqueezylaravel-for-a-polar-package)
- [7. Test plan](#7-test-plan)
- [8. Cutover-day steps](#8-cutover-day-steps)
- [9. Rollback](#9-rollback)
- [10. Tax and merchant-of-record notes for South African sellers](#10-tax-and-merchant-of-record-notes-for-south-african-sellers)
- [Sources (checked 1 December 2026, Africa/Johannesburg; Migration Hub, fees and package version re-checked 2 December 2026)](#sources-checked-1-december-2026-africajohannesburg-migration-hub-fees-and-package-version-re-checked-2-december-2026)
- [If you would rather not run the cutover yourself](#if-you-would-rather-not-run-the-cutover-yourself)

## 1. Key dates

| Date | What official docs say | Source |
| --- | --- | --- |
| 16 November 2026 | Lemon Squeezy closed new store sign-ups. | [JR Farr, Lemon Squeezy blog](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy); [migration guide](https://docs.lemonsqueezy.com/migration) |
| **2 December 2026** | Official docs still say migration tooling for **Stripe Managed Payments** “will be available on December 2, 2026” at `app.lemonsqueezy.com/migration` for eligible stores, and that Lemon Squeezy “will email you when it’s ready.” Re-checked 2 December 2026 (around 11:05, Africa/Johannesburg): the public docs were unchanged, and the Hub URL redirects to sign-in, so the Hub is not publicly confirmed live. | [migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq) |
| Mid-January 2027 | Latest date Lemon Squeezy recommends starting, because an end-to-end move can take four to eight weeks. | [migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq) |
| **31 March 2027** | Lemon Squeezy stops processing transactions, including subscription renewals. The deadline will not be extended. Existing stores keep working until then. | [goodbye post](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy); [migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq) |

Lemon Squeezy will send reminders as the deadline approaches. Completed revenue is paid out if the account is in good standing; keep payout details current. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))

Polar’s own migration guide also uses the 31 March 2027 stop date, and asks you to finish the move before then. ([Polar: Migrate from Lemon Squeezy](https://polar.sh/docs/migrate-lemon-squeezy))

---

## 2. Two different migration paths

These are easy to mix up. This checklist is for the Polar path.

**Path A — Lemon Squeezy’s Migration Hub, to Stripe Managed Payments.** Official tooling at `app.lemonsqueezy.com/migration` is described as a guided move to Managed Payments for eligible stores. ([migration guide](https://docs.lemonsqueezy.com/migration)) Managed Payments is only available to businesses based in Stripe’s supported locations (the United States, Canada, a list of European countries including the United Kingdom, Switzerland, Norway and Liechtenstein, plus Australia, Hong Kong, Japan and Singapore). **South Africa is not on that list.** ([Stripe: Managed Payments eligibility](https://docs.stripe.com/payments/managed-payments/eligibility)) If Managed Payments is not available where the business is based, or it lacks features you rely on, Lemon Squeezy says you must move to another provider. ([migration guide](https://docs.lemonsqueezy.com/migration); [goodbye post](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy)) Lemon Squeezy also suggests, after advice from your tax and legal advisors, that some businesses may form an entity in a country Managed Payments supports, for example through Stripe Atlas. ([migration guide](https://docs.lemonsqueezy.com/migration))

**Path B — Polar’s migration, which this guide follows.** Polar moves subscriptions, customers, licence keys and files through **Settings → Migrations**. Most customers do not need to enter their card again, with the exceptions listed in section 5. ([Polar: Migrate from Lemon Squeezy](https://polar.sh/docs/migrate-lemon-squeezy)) South Africa is on Polar’s payout-country list. ([Polar: Supported countries](https://polar.sh/docs/merchant-of-record/supported-countries))

If you are eligible for Managed Payments and it covers what you sell, start with Path A. This guide is for sellers who are going to Polar instead, including South African Laravel sellers who cannot use Managed Payments.

---

## 3. What Lemon Squeezy’s migration tooling does

**Re-checked 2 December 2026, around 11:05 (Africa/Johannesburg):** official docs still speak in the future tense. The Migration Hub “will be available on December 2, 2026” and Lemon Squeezy “will email you when it’s ready.” ([FAQs](https://docs.lemonsqueezy.com/migration/faq); [migration guide](https://docs.lemonsqueezy.com/migration)) The same pages still describe this tooling only as a move to Stripe Managed Payments. Polar is not named; other destinations remain “another provider.” As of this re-check, `app.lemonsqueezy.com/migration` redirects to a sign-in page, so the Hub is not publicly confirmed live, and we have not found official docs that describe this Hub migrating a store **to Polar**. Re-check [the migration guide](https://docs.lemonsqueezy.com/migration) and [the FAQs](https://docs.lemonsqueezy.com/migration/faq) if those pages change.

What the current official docs say the Managed Payments tooling **will** do, once it launches, for **eligible** stores moving to Managed Payments:

- Create a Stripe sandbox with copies of products and Checkout / payment links, so you can test before changing the live store.
- Create products in Stripe automatically.
- Migrate customers automatically and provide a report mapping Lemon Squeezy IDs to Stripe IDs.
- Help you review which subscriptions are eligible and match each Lemon Squeezy product to the corresponding Stripe product.
- Notify customers, with at least 14 days’ notice before eligible subscriptions move, and migrate eligible subscriptions automatically.

Sources: [migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq).

The same docs also say what changes or is left out on the Managed Payments path (this is **not** the Polar path, but it is what the official tool is built for):

- Product variants become individual Stripe products; long descriptions may be shortened; only the first eight images migrate. Digital fulfilment is not set up automatically. Changes are not synced both ways. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))
- PayPal subscriptions cannot migrate as PayPal subscriptions. Cash App Pay can migrate to Managed Payments, but not to another provider. Some customers, including those with India-issued cards, must reauthorise. ([migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq))
- Managed Payments does not include PayPal, storefronts, digital fulfilment (files, licence keys, download links), or affiliates. Checkout becomes Stripe Checkout and Payment Links. ([migration guide](https://docs.lemonsqueezy.com/migration))
- Lemon Squeezy checkout links, storefront URLs, embeds, API endpoints and webhooks do **not** redirect automatically. You must update and test them yourself. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))

**To move to Polar rather than Managed Payments**, Lemon Squeezy tells you to contact the new provider, and to complete the intake form under **My account → Settings → Migration** if you need to move data or subscriptions. **Only subscriptions paid by card are eligible for migration to another provider.** ([migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq)) Polar’s guide then walks you through requesting that card copy with Polar as the destination (section 5).

---

## 4. Export customers, products and subscriptions

Do this before you change checkout or switch billing, and again before 31 March 2027. Lemon Squeezy tells you to export data you may need in future, such as customers, orders and subscriptions, and to keep the account contact email up to date. ([migration guide](https://docs.lemonsqueezy.com/migration))

**Orders (dashboard CSV).** On the Orders page, use the Export button. Lemon Squeezy emails a CSV to the store owner. The file includes order identifiers, product and variant names, customer name and email, country, amounts, tax fields and the UTC date. ([Exporting Orders](https://docs.lemonsqueezy.com/help/orders/exporting-orders))

**Customers, subscriptions, licence keys and a complete order list (API).** As of 1 December 2026, we have not found an official dashboard CSV export for billing customers or subscriptions (as opposed to orders). Official list endpoints, filterable by `store_id`, are:

- Customers: [List all customers](https://docs.lemonsqueezy.com/api/customers/list-all-customers)
- Orders: [List all orders](https://docs.lemonsqueezy.com/api/orders/list-all-orders)
- Subscriptions: [List all subscriptions](https://docs.lemonsqueezy.com/api/subscriptions/list-all-subscriptions)
- Licence keys: [List all license keys](https://docs.lemonsqueezy.com/api/license-keys/list-all-license-keys)

Paginate until there is no next page. ([API requests](https://docs.lemonsqueezy.com/api/getting-started/requests))

**Email subscribers (different dataset).** Lemon Squeezy also documents a CSV export of *email* subscribers (buyers plus people added by form or by hand). That file is a mailing-list export (status, opens, clicks). It is not a substitute for the subscriptions API export. ([Exporting Subscribers](https://docs.lemonsqueezy.com/help/email/exporting-subscribers))

These exports contain your customers' personal information (names, emails, addresses, card brand and last 4). Keep them encrypted, limit who can open them, and delete copies you no longer need (POPIA in South Africa; GDPR if you have EU or UK customers).

**Tax documents.** Historical tax documents are issued through the payout account you used (for example Stripe Express, PayPal or Wise). Download and keep what you need before access ends on 31 March 2027. ([FAQs](https://docs.lemonsqueezy.com/migration/faq); [migration guide](https://docs.lemonsqueezy.com/migration))

**Recommended practice:** store these exports somewhere you control, and keep a simple map of Lemon Squeezy customer, subscription, product/variant and licence-key IDs. You will need those IDs when webhooks from both providers are in flight.

---

## 5. Polar import, and what carries over

Work through Polar’s official steps under **Settings → Migrations**. Steps 4 and 5 happen in your app; the others happen in Polar, and step 6 guides you through the Lemon Squeezy card-copy request. ([Polar: Migrate from Lemon Squeezy](https://polar.sh/docs/migrate-lemon-squeezy))

1. Connect your Lemon Squeezy store with an API key.
2. Assess and import your catalog. Polar checks what can move, then imports products, discounts and customers. **Billing stays on Lemon Squeezy** at this stage.
3. Set up benefits. Polar can bring over licence keys, files and links.
4. Update your app (especially licence-key checks) before you switch any subscription.
5. Move **new sales** to Polar, so new buyers get the same products and benefits. Existing subscriptions keep renewing on Lemon Squeezy until you switch them.
6. Move saved cards. Request the copy in Lemon Squeezy, with Polar as the destination. Polar says Lemon Squeezy copies customers and their saved cards, and that this usually starts within a week.
7. Switch billing to Polar. For each subscription you select, Polar cancels it on Lemon Squeezy and bills the next renewal on Polar.

### What Polar says carries over

- **Products, discounts and customers** are imported in step 2. Billing does not move until you switch a subscription. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
- **Most saved cards**, so most customers do not need to re-enter a card. See exceptions below.
- **Licence keys**, with the same activation limit. Customers keep the key, its expiry date and activated devices, with the exceptions below.
- **Files**, copied into a file-download benefit.
- **Links**, as a custom benefit.

([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

### What Polar says does not carry over cleanly

**Payment methods that cannot move:** PayPal; India-issued cards (the card moves, but the approval India requires for recurring charges does not); Cash App Pay and Link. Those subscriptions still switch. If Polar has another copied card for that customer, it uses it. Otherwise the first Polar renewal fails, and Polar asks the customer for payment details. Polar also does not yet offer PayPal at checkout. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

This matches Lemon Squeezy’s rule that only card subscriptions can be handed to another provider, and that PayPal subscriptions cannot migrate as PayPal subscriptions. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))

**Licence-key exceptions:** disabled or expired keys are not created on Polar (files and links can still move); a customer who bought the same product more than once keeps one key on Polar; usage and validation counts start at zero; a rare key collision inside your Polar organisation issues a new key. Devices activated on Lemon Squeezy *after* the key moved are not on Polar and need a one-time activation there. Keys with unlimited activations have no device limit on Polar; existing devices keep working but Polar doesn't activate new ones, so validate those keys without a device ID. The rare activation whose ID isn't a standard UUID needs a one-time activation on Polar. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

**Historical orders** stay on Lemon Squeezy. Polar’s published migration-planning prompt says not to create Polar orders for old Lemon Squeezy purchases; past one-time buyers get benefits through the Benefits step. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy), coding assistant prompt)

**Switching cannot be undone.** A subscription that renews within 24 hours stays on Lemon Squeezy so it is not charged twice; Polar marks it skipped, and you start the switch again after that renewal. A subscription already cancelled on Lemon Squeezy still switches, and Polar ends it on the same date instead of renewing it. Polar does not send a separate “we’ve switched you” email; the first renewal reminder and the first Polar receipt include a short note. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

**What you can sell.** Polar is built for software and digital products: SaaS, apps, plugins, templates, courses, premium content and similar. Some categories aren't supported, such as physical goods and human services, and others need a closer look before approval. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

---

## 6. Webhooks, and swapping `lemonsqueezy/laravel` for a Polar package

Lemon Squeezy checkout links, embeds, APIs and webhooks do not redirect automatically. You have to point the app at the new provider and test before you send live traffic there. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))

### Keep Lemon Squeezy webhooks safe during the switch

When Polar switches a subscription, Lemon Squeezy treats it as a cancellation and sends `subscription_cancelled`, then later `subscription_expired`. Lemon Squeezy also sends `subscription_updated` with those events. If your handlers revoke access or start churn email on those events, they will do that to customers who only switched. Turn off Lemon Squeezy’s cancellation emails in store email settings before you switch anyone. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy); [Lemon Squeezy event types](https://docs.lemonsqueezy.com/help/webhooks/event-types))

Official Lemon Squeezy event names include `subscription_cancelled` (“cancelled manually by the customer or store owner”; the subscription enters a grace period until the next billing date) and `subscription_expired` (the subscription has ended after cancellation, or after dunning). `subscription_updated` is sent as a catch-all whenever subscription data changes, including on cancellation and expiry. ([Lemon Squeezy event types](https://docs.lemonsqueezy.com/help/webhooks/event-types))

The official Laravel package, [`lemonsqueezy/laravel`](https://github.com/lmsqueezy/laravel) (Packagist: [`lemonsqueezy/laravel`](https://packagist.org/packages/lemonsqueezy/laravel)), receives webhooks at `/lemon-squeezy/webhook` by default and dispatches `LemonSqueezy\Laravel\Events\SubscriptionCancelled`, `SubscriptionExpired` and `SubscriptionUpdated` after it has handled the payload. Review any listeners on those events, and any of your own code that grants or revokes access, before the first switch. Also check `subscription_updated` handlers, and any code that relies on the package's local status (`subscribed()`, `onGracePeriod()`). After a switch, those return 'cancelled/expired' for that customer, so read access from Polar for switched subscriptions. ([package README](https://github.com/lmsqueezy/laravel); [event types](https://docs.lemonsqueezy.com/help/webhooks/event-types))

### Install a Polar Laravel package — and be honest about what already exists

There is already a community Laravel package for Polar: [`danestves/laravel-polar`](https://packagist.org/packages/danestves/laravel-polar). Polar documents it as the Laravel adapter, and states clearly that **it is not maintained or officially supported by Polar**. ([Polar: Laravel adapter](https://polar.sh/docs/integrate/sdk/adapters/laravel)) Nexence is not claiming to be first. Wendgate, when it ships, is intended as a Lemon Squeezy-to-Polar *swap and cutover* layer, not “the first Polar Laravel package.” Until that ships, this checklist uses the package that already exists.

As of 1 December 2026: latest release v3.4.0 (9 November 2026), MIT licence, requires PHP 8.3+ and Laravel 11, 12 or 13. `lemonsqueezy/laravel` 1.9.0 allows PHP 8.2, so apps on PHP 8.2 or Laravel 10 must upgrade first. ([Packagist: danestves/laravel-polar](https://packagist.org/packages/danestves/laravel-polar); [GitHub releases](https://github.com/danestves/laravel-polar/releases); [Polar: Laravel adapter](https://polar.sh/docs/integrate/sdk/adapters/laravel); [Packagist: lemonsqueezy/laravel](https://packagist.org/packages/lemonsqueezy/laravel))

Install it with `composer require danestves/laravel-polar` and `php artisan polar:install` (or publish the config, migrations and views yourself). It provides a `Billable` trait, checkout, subscriptions, orders, the customer portal, and webhook handling. ([Polar: Laravel adapter](https://polar.sh/docs/integrate/sdk/adapters/laravel); [package README](https://github.com/danestves/laravel-polar))

The package supports the `subscription.migrated` webhook and dispatches `Danestves\LaravelPolar\Events\SubscriptionMigrated` (with `$billable` and `$subscription`). Enable that event on your Polar webhook endpoint. ([package README](https://github.com/danestves/laravel-polar))

### Polar webhooks to treat as the cutover signal

Polar sends `subscription.migrated` when it takes over billing of a subscription migrated from another provider. The payload includes `provider` and `provider_subscription_id`. Polar does **not** also send `subscription.created` or `subscription.active` on this path. At cutover Polar also sends `subscription.updated`, `customer.state_changed`, `benefit_grant.created`, and `customer.updated` if a copied card is set as the default. Delivery order is not guaranteed. ([Polar: Webhook events](https://polar.sh/docs/integrate/webhooks/events); [Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

Polar’s access-control guidance: prefer `customer.state_changed` for access, and `order.paid` for fulfilment. `subscription.canceled` does not end access; the customer keeps it until `subscription.revoked`. ([Polar: Webhook events](https://polar.sh/docs/integrate/webhooks/events))

**Recommended practice, from Polar’s published planning prompt:** keep Lemon Squeezy webhooks working for subscriptions that have not switched; record exactly one billing system per subscription; use Polar’s `subscription.migrated` event (with `provider` set to `lemon_squeezy`) as the switch signal; do not treat `benefit_grant.created` for past one-time buyers as a new sale; do not delete Lemon Squeezy code after the first batch. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

### Licence-key checks, if your app validates keys

Polar’s rule: ship an update *before* you switch any subscription. Check the key with Polar first; ask Lemon Squeezy only when Polar does not have the key yet. If Polar answers that the key is no longer active or has expired, do **not** fall back to Lemon Squeezy (after a Polar refund the old key often still works there). Any Polar answer other than 200 or 404 is an outage, not an invalid key. Once a key is on Polar, only Polar’s answer counts. A saved Lemon Squeezy `instance_id` works as Polar’s `activation_id`. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

---

## 7. Test plan

Use Polar’s sandbox to try Polar without moving real money, then complete production onboarding when you are ready. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy)) Polar reviews your account before you can take live payments. ([Polar: Payout accounts](https://polar.sh/docs/features/finance/accounts))

Work through these checks before you switch live subscriptions. Items in *italics* are **recommended practice**; the rest follow official docs.

1. *Export a fresh copy of customers, orders, subscriptions and licence keys, and confirm totals against the Lemon Squeezy dashboard.* These exports contain your customers' personal information. Keep them encrypted, limit who can open them, and delete copies you no longer need (POPIA in South Africa; GDPR if you have EU or UK customers).
2. Import the catalog in Polar (or in the sandbox first) and *spot-check products, prices, intervals, discounts and customer emails against the export.* Polar warns you not to match catalogs by name alone. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
3. Set up benefits and *confirm a past one-time buyer can see files or keys in the Polar customer portal, without treating `benefit_grant.created` as a new sale.* ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy); [Polar webhook events](https://polar.sh/docs/integrate/webhooks/events))
4. Install and configure `danestves/laravel-polar` in a non-production environment, including webhook signature verification. The package can fake webhooks in tests. ([Polar: Laravel adapter](https://polar.sh/docs/integrate/sdk/adapters/laravel); [package README](https://github.com/danestves/laravel-polar))
5. *Place a test purchase on Polar:* checkout, payment, webhook delivery, access grant, customer portal, and (if you use them) licence-key validate/activate.
6. If you validate licence keys, test all four Polar answers in the official table: 200 (valid); 404 rejected (invalid, no Lemon Squeezy fallback); 404 not found (fall back to Lemon Squeezy); any other response (outage, not invalid). ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
7. *Simulate a switch in staging:* fire or fake `subscription.migrated` and the Lemon Squeezy `subscription_cancelled`, `subscription_expired` and `subscription_updated` events, and confirm access is not revoked, no churn email is sent, and `subscribed()` / `onGracePeriod()` are not used as the access check for that customer.
8. *List PayPal, Link, Cash App Pay and India-issued-card subscribers from your export,* and draft the customer-portal message Polar recommends, so they can update a payment method after the switch if no other card was copied. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
9. *Confirm new-sale checkout already points at Polar, and that Lemon Squeezy remains the billing system for unswitched subscriptions.* ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
10. *Do not switch a subscription that renews within 24 hours.* Polar will skip those anyway. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

---

## 8. Cutover-day steps

Do these on the day you switch billing for a batch of live subscriptions, after the app update is shipped and the card copy has completed.

1. **Confirm the app update is in production**, especially licence-key checks, if you use keys. Polar says that once a subscription switches, its key is on Polar, and an app that only asks Lemon Squeezy cannot rely on it. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
2. **Turn off Lemon Squeezy cancellation emails** in the store’s email settings. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
3. **Re-check Lemon Squeezy webhook handlers** so `subscription_cancelled`, `subscription_expired` and `subscription_updated` do not revoke access or start churn flows for switched subscriptions. Also check any code that relies on the package's local status (`subscribed()`, `onGracePeriod()`). After a switch, those return 'cancelled/expired' for that customer, so read access from Polar for switched subscriptions. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy); [event types](https://docs.lemonsqueezy.com/help/webhooks/event-types); [package README](https://github.com/lmsqueezy/laravel))
4. *Tell subscribers before you switch them that Polar will bill renewals as merchant of record, and update your terms and privacy policy to name Polar.* Polar does not send a separate “we’ve switched you” email, so a renewal or receipt may otherwise be the first notice they see. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
5. *Skip anyone whose renewal is inside 24 hours; come back after that renewal.* ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
6. **Switch the selected subscriptions in Polar (Settings → Migrations).** Polar cancels each one on Lemon Squeezy and bills the next renewal on Polar. This cannot be undone. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
7. **Watch for `subscription.migrated`** (and `customer.state_changed`) and *confirm each switched ID is now marked as billed by Polar, and only by Polar.* ([Polar webhook events](https://polar.sh/docs/integrate/webhooks/events))
8. *Watch the first Polar renewals,* especially for payment methods that cannot move. Polar will ask those customers for new details if no other card was copied. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
9. *Keep Lemon Squeezy running for anything not yet switched.* Polar’s sequence is: new sales first, then switch existing subscriptions in batches. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))

---

## 9. Rollback

**A Polar switch cannot be undone.** That is Polar’s official rule, not a suggestion. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy)) There is no documented “move this subscription back to Lemon Squeezy” action.

What you *can* still do:

- **Before any switch:** stop. New sales can stay on Lemon Squeezy, or you can point new sales at Polar while existing subscriptions remain on Lemon Squeezy. That split is the official sequence. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
- **After a bad switch:** you cannot reverse it in Polar. *Recommended practice:* keep Lemon Squeezy credentials and webhook handlers in place, keep historical records, and fix access in your app using Polar as the source of truth for that subscription. If a first renewal fails because the payment method could not move, Polar already tells those customers to update details in the customer portal.
- **Do not delete Lemon Squeezy code after the first batch.** Polar’s published cleanup gates are: no new Lemon Squeezy checkouts; every subscription switched or moved to a new Polar checkout; licence-key checks answered by Polar for the app versions that matter; both providers’ webhooks understood until the last switch; support able to find transactions from either era; Lemon Squeezy history retained for accounting; credentials revoked only after the final check. ([Polar migrate guide](https://polar.sh/docs/migrate-lemon-squeezy))
- **Feature-flag rollback of *new* Polar checkouts** (pointing new sales back to Lemon Squeezy) remains possible until 31 March 2027, while Lemon Squeezy is still processing. *Recommended practice only.* After 31 March 2027, Lemon Squeezy will not process transactions, including renewals. ([migration guide](https://docs.lemonsqueezy.com/migration))

---

## 10. Tax and merchant-of-record notes for South African sellers

This section is a reading of published vendor and SARS docs. It is not legal or tax advice. Speak to your accountant before you change billing entity.

**Why Managed Payments is usually not the path from South Africa.** Stripe’s Managed Payments eligibility list of supported business locations does not include South Africa. ([Stripe: Managed Payments eligibility](https://docs.stripe.com/payments/managed-payments/eligibility)) Lemon Squeezy says that if Managed Payments is not available where the business is based, you need to move to another provider, and that if you move to a provider that is *not* a merchant of record, your business becomes responsible for tax compliance in every applicable jurisdiction. ([migration guide](https://docs.lemonsqueezy.com/migration); [FAQs](https://docs.lemonsqueezy.com/migration/faq))

**Polar as merchant of record.** Polar is a merchant of record: it resells your software and takes on sales-tax liability in the countries you sell to, collecting and remitting VAT, GST and similar taxes. You remain responsible for **income tax** on your earnings in your own country. ([Polar: Merchant of Record](https://polar.sh/docs/merchant-of-record/introduction); [Polar: Taxes](https://polar.sh/docs/features/finance/taxes); [Polar: Supported countries](https://polar.sh/docs/merchant-of-record/supported-countries)) Polar's docs don't list where it is currently registered. If many of your buyers are in South Africa, ask Polar how SA VAT on your sales is handled before you switch. Do not assume Polar is registered for VAT with SARS.

Polar's docs say it handles sales tax such as VAT and GST and that you remain responsible for income tax in your own country. That doesn't settle your own South African VAT position. If you are, or will become, a VAT vendor (SARS's compulsory registration threshold is R2.3 million of taxable supplies in 12 months, from 1 April 2026), ask your tax practitioner how sales made through Polar as merchant of record should be treated. Sources: [SARS: Register for VAT](https://www.sars.gov.za/types-of-tax/value-added-tax/register-for-vat/); [SARS: What is the new threshold for VAT registration?](https://www.sars.gov.za/faq/what-is-the-new-threshold-for-vat-registration/).

**Payouts to South Africa.** Polar pays out to individuals and businesses through Stripe Connect Express. Selling as an individual depends on Stripe supporting individuals in your country (Polar's FAQ shows how to check). The payout bank account must be a South African, rand account for a South African business. Customers pay Polar; you need a working payout account before Polar will collect. Polar reviews your account before you can take live payments. ([Polar: Supported countries](https://polar.sh/docs/merchant-of-record/supported-countries); [Polar: Payout accounts](https://polar.sh/docs/features/finance/accounts))

**Fees, as published on 1 December 2026 (they can change).** Polar’s free Starter plan is 5% + 50¢ per transaction. Paid plans lower the rate in exchange for a monthly fee (Pro $20 / 3.8% + 40¢, Growth $100 / 3.6% + 35¢, Scale $400 / 3.4% + 30¢). Fees are calculated on the total the customer pays, including tax. Cards issued outside the US add 1.5%, which applies to every South African-issued card. Disputes cost $15 each, whatever the outcome. Payouts carry Stripe's fees, which Polar passes on without markup: 0.25% + $0.25 per payout; a $2 active-payout-account fee when you have not had another payout in the previous 30 days; and a cross-border transfer fee of 0%–1.25%, depending on the payout country. Organisations created before 27 May 2026 may still be on the Early Member rate (4% + 40¢, plus 0.5% on subscriptions). Rates as published on 1 December 2026. ([Polar: Fees](https://polar.sh/docs/merchant-of-record/fees); [Polar: Balance and payouts](https://polar.sh/docs/features/finance/payouts))

**Keep Lemon Squeezy tax records.** Download payout-account tax documents before 31 March 2027. ([FAQs](https://docs.lemonsqueezy.com/migration/faq))

---

## Sources (checked 1 December 2026, Africa/Johannesburg; Migration Hub, fees and package version re-checked 2 December 2026)

- [Saying goodbye to Lemon Squeezy](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy) — JR Farr, 16 November 2026
- [Lemon Squeezy is winding down](https://docs.lemonsqueezy.com/migration)
- [Lemon Squeezy wind-down FAQs](https://docs.lemonsqueezy.com/migration/faq)
- [Exporting Orders](https://docs.lemonsqueezy.com/help/orders/exporting-orders)
- [Exporting Subscribers](https://docs.lemonsqueezy.com/help/email/exporting-subscribers) (email list, not billing subscriptions)
- [List all customers](https://docs.lemonsqueezy.com/api/customers/list-all-customers)
- [List all orders](https://docs.lemonsqueezy.com/api/orders/list-all-orders)
- [List all subscriptions](https://docs.lemonsqueezy.com/api/subscriptions/list-all-subscriptions)
- [List all license keys](https://docs.lemonsqueezy.com/api/license-keys/list-all-license-keys)
- [Lemon Squeezy webhook event types](https://docs.lemonsqueezy.com/help/webhooks/event-types)
- [lmsqueezy/laravel](https://github.com/lmsqueezy/laravel) / [Packagist: lemonsqueezy/laravel](https://packagist.org/packages/lemonsqueezy/laravel)
- [Stripe: Managed Payments eligibility](https://docs.stripe.com/payments/managed-payments/eligibility)
- [Polar: Migrate from Lemon Squeezy](https://polar.sh/docs/migrate-lemon-squeezy)
- [Polar: Webhook events](https://polar.sh/docs/integrate/webhooks/events)
- [Polar: Laravel adapter](https://polar.sh/docs/integrate/sdk/adapters/laravel)
- [danestves/laravel-polar](https://github.com/danestves/laravel-polar) / [Packagist](https://packagist.org/packages/danestves/laravel-polar) / [Releases](https://github.com/danestves/laravel-polar/releases)
- [Polar: Merchant of Record](https://polar.sh/docs/merchant-of-record/introduction)
- [Polar: Supported countries](https://polar.sh/docs/merchant-of-record/supported-countries)
- [Polar: Payout accounts](https://polar.sh/docs/features/finance/accounts)
- [Polar: Taxes](https://polar.sh/docs/features/finance/taxes)
- [Polar: Fees](https://polar.sh/docs/merchant-of-record/fees)
- [Polar: Balance and payouts](https://polar.sh/docs/features/finance/payouts)
- [SARS: Register for VAT](https://www.sars.gov.za/types-of-tax/value-added-tax/register-for-vat/)
- [SARS: What is the new threshold for VAT registration?](https://www.sars.gov.za/faq/what-is-the-new-threshold-for-vat-registration/)
- [SARS VAT-REG-02-G02: Supply of Electronic Services by Foreign Suppliers and Foreign Intermediaries](https://www.sars.gov.za/wp-content/uploads/Ops/Guides/VAT-REG-02-G02-Supply-of-Electronic-Services-by-Foreign-Suppliers-and-Foreign-Intermediaries-External-Guide.pdf)

## If you would rather not run the cutover yourself

Nexence can work with you on the move, for one Laravel app moving one Lemon Squeezy store that uses the standard `lemonsqueezy/laravel` integration, with up to about 250 active subscriptions and 10 products. The scope is the code swap, the webhooks, a test run, and a cutover day we'll work through together. The price is R9,500, which is the full price (Nexence is not VAT-registered, so no VAT is added). The price includes one test run and one cutover, and re-runs caused by the client are quoted separately. Work that is more complex — several stores or apps, custom or usage-based billing, or heavy use of licence keys — is quoted separately.

Payment is 50% upfront (R4,750), 50% (R4,750) before cutover day, after a successful test run. If the job stops before the test run, Nexence keeps R2,500 and refunds the rest of the deposit, as set out in the service agreement. After the test run there is no refund, except where the law requires it.

Lemon Squeezy and Polar control card copying, account approval and timing, and some payment methods (PayPal, Link, Cash App Pay, India-issued card mandates) can't move, so we can't guarantee that every subscription will switch without the customer taking action, or that Polar will approve an account on any given timetable. This isn't tax or legal advice; we work alongside your accountant. Where we handle your customers' personal information, we do so under a written operator agreement (POPIA).

The work is provided by White Wolf Studio ZA (Pty) Ltd, trading as Nexence (registration number 2026/274611/07).

Nexence's liability for the job is capped at the fees you have actually paid for it, and the service agreement excludes indirect and consequential loss as far as South African law allows. Full terms, including what the cap can't cover, are in the service agreement we send before work starts.

---
