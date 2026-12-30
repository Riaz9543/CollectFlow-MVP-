# CollectFlow — Invoice Follow-up & Payment Action Desk

**Stop losing track of unpaid client invoices.**

CollectFlow helps freelancers, consultants and small agencies manage overdue invoices and understand what is preventing payment.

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
- Store records in browser local storage. No login, backend, API key or build step is required.

## Run

Open `index.html` in a modern browser such as Chrome, Edge, Firefox or Safari. Use **Load demo data** to explore fictional sample records.

## CSV import

Required columns: `client`, `ref`, `amount`, `due`.

Optional columns: `currency`, `blocker`, `promise`, `next`, `context`, `status`.

Dates use `YYYY-MM-DD`. Supported currencies include USD, EUR, GBP, BDT, INR, CAD and AUD.

## Privacy and limitations

Invoice data stays in the current browser profile's local storage. Export backups regularly. Clearing browser data or switching devices may make records unavailable.

CollectFlow does not send email, WhatsApp or SMS, process payments, connect to banks or accounting software, synchronize across devices, or support multiple users. It does not provide legal or accounting advice and does not guarantee invoice recovery. Verify invoice balances before acting. This is an operational helper, not an accounting system of record.

## Validation

This is an early local-first MVP. It is not market-validated or production-certified. The proposed US$9 early-access price is only a hypothesis and should not be treated as validated demand or published as a confirmed offer before customer testing.
