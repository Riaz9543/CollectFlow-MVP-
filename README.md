# CollectFlow — Invoice Follow-up & Payment Tracker

**Stop losing track of unpaid client invoices.**

CollectFlow helps freelancers, consultants and small businesses track unpaid invoices, understand payment blockers and organize practical follow-up actions.

## Features

- Add, edit, review and delete invoice records.
- Track client, invoice reference, amount, currency and due date.
- Classify blockers: no response, promised date, approval pending, missing document, dispute, partial payment or other.
- Highlight follow-ups due and missed payment promises.
- Get practical next-action recommendations based on the recorded blocker.
- Generate professional follow-up message drafts for manual review and sending.
- Update workflow status, record context and mark invoices paid.
- Search and filter invoice records.
- Import and export CSV files.
- Store records in browser local storage for the free tier.
- Export and import CSV files for portable backups.
- Firebase backup is intentionally disabled in the current build. No Firebase project is hard-coded or connected. Cloud backup must not be sold until a dedicated project, Firestore rules, server-side Whop entitlement verification and expiry handling are implemented and tested.

## Run

Open `index.html` in a modern browser such as Chrome, Edge, Firefox or Safari. Use **Load demo data** to explore fictional sample records.


## Get CollectFlow

- **Free access on Whop:** https://whop.com/checkout/ch_fS2htiSBoxk44mH/
- **Open the app:** https://riaz9543.github.io/CollectFlow-MVP-/

The currently visible Whop offer is free access for local invoice tracking and CSV import/export. Cloud backup is not yet available for purchase; no paid backup plan is currently active.

## CSV import

Required columns: `client`, `ref`, `amount`, `due`.

Optional columns: `currency`, `blocker`, `promise`, `next`, `context`, `status`.

Dates use `YYYY-MM-DD`. Supported currencies include USD, EUR, GBP, BDT, INR, CAD and AUD.

## Privacy and limitations

Free-tier invoice data stays in the current browser profile's local storage. Export backups regularly. Clearing browser data or switching devices may make records unavailable. Cloud backup is not included in the free plan and must not be advertised as an available paid feature until payment verification and Firestore security rules have been implemented and tested.

CollectFlow does not send email, WhatsApp or SMS, process payments, connect to banks or accounting software, synchronize across devices, or support multiple users. It does not provide legal or accounting advice and does not guarantee invoice recovery. Verify invoice balances before acting. This is an operational helper, not an accounting system of record.

## Cloud backup release gate

Cloud backup is deliberately disabled in the app. The previous source contained a hard-coded Firebase configuration for project `invoices-41790`; this has been removed because its ownership and isolation could not be verified. Do not paste another product's Firebase configuration into CollectFlow. A dedicated CollectFlow Firebase project must be selected or created, Email/Password Authentication enabled, Firestore provisioned, and per-user security rules deployed. Paid backup access must be checked on a trusted server using verified Whop membership data; client-side flags are not a security boundary. Restore must validate backup ownership and record shape. Subscription cancellation/expiry must revoke paid backup access. Only after those checks pass should a paid Whop variant be made visible.

## Validation

This is an early local-first MVP. It is not market-validated or production-certified. No paid cloud-backup price is currently active. Pricing should be decided only after secure backup is working and early users confirm that cross-device restore is valuable.
