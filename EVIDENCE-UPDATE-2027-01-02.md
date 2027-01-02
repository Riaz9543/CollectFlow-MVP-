# CollectFlow evidence update — 2 January 2027

## Decision status

Keep CollectFlow as a free-first, local invoice follow-up desk. Do not sell Firebase backup yet. The pain of late payment is well evidenced, but willingness to pay specifically for a lightweight tracker or backup-only upgrade is not.

## Current problem evidence

1. **QuickBooks / Intuit, 2026 Small Business Late Payments Report.** 59% of surveyed small businesses said at least some invoices were overdue by 30+ days, up from 47% in the prior year; businesses awaiting payment were owed an average $17,700. 39% said a late payment made it harder to cover payroll or bills. This is vendor-sponsored survey evidence, not a universal population estimate.
   - https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/
   - Summary: https://www.firmofthefuture.com/news/small-business-late-payments-report-2026/

2. **Coface, 12 November 2026, 2026 Payment Survey summary.** 90% of UK businesses experienced at least one late payment; average delay was 34 days; more than half said delays were becoming more frequent. 61% of micro/small businesses expected delays to increase. This is UK SME evidence and should not be treated as Bangladesh-specific.
   - https://www.coface.uk/news-economy-and-insights/how-uk-smes-are-being-impacted-by-late-payments-in-2026

3. **Chaser, 2026 Accounts Receivable Report.** Its executive summary says 92% typically receive invoices late and 76% spend at least three hours weekly on AR. Its methodology section says 163 complete validated responses, despite the page summary also describing a 300+ professional survey; use cautiously and do not treat as representative. The report is produced by an AR software vendor.
   - https://www.chaserhq.com/the-2026-accounts-receivable-report

4. **First-hand complaints, Reddit, October 2026.** Freelancers describe spreadsheet-plus-calendar tracking, forgetting to follow up once client volume rises, and difficulty making second/third reminders firm without sounding rude. Another commenter says a spreadsheet can be enough when properly structured. These are qualitative anecdotes, not prevalence data.
   - https://www.reddit.com/r/freelancing/comments/1wuu9xa/freelancers_how_do_you_handle_unpaid_invoices_and/
   - https://www.reddit.com/r/freelancing/comments/1wuu9xa/freelancers_how_do_you_handle_unpaid_invoices_and/

5. **First-hand complaints, Reddit, 21 August 2026.** A freelancer asks how often to chase overdue clients without seeming pushy, reflecting uncertainty around cadence and escalation.
   - https://www.reddit.com/r/Invoice/comments/1vufvog/best_way_to_follow_up_on_overdue_invoices_from/

## Buyer and workflow

- Candidate buyer: solo freelancers, consultants and very small creative/service agencies that issue recurring client invoices and do not have a dedicated receivables person.
- Trigger: invoice becomes overdue, client goes quiet, promises a date, disputes scope, or asks for missing paperwork.
- Recurring workflow: check due invoices; identify blocker; decide whether to wait, clarify, resend documents or follow up; record the next date; repeat until paid.
- Current workaround: spreadsheet plus calendar, email templates, or the reminders built into a full invoicing/accounting package.
- Impact: delayed cash and time spent tracking/chasing. The sources above quantify broad SME/AR pain, but not the exact economic impact for the specific freelancer segment.
- Willingness to pay: **not validated**. No verified buyer interview, pre-order, paid member or conversion data is available.

## Competitive position and gap

- Full AR products such as Chaser sell automation and integrations to finance teams; they are broader and more expensive than a small freelancer workflow.
- Accounting products such as Xero/QuickBooks/Wave include invoice status and reminder features, making a generic invoice tracker weakly differentiated.
- The free spreadsheet/calendar workaround is a serious substitute.
- CollectFlow's defensible hypothesis is a small, manually controlled exception desk: record the blocker, know the next action, prepare a context-appropriate message, and keep the workflow simple. This is not yet proven to be a unique advantage.

## Product and pricing decision

- Free tier: local invoice tracking, blockers, next action, message drafts and CSV import/export.
- Paid feature candidate: secure cross-device cloud backup and restore only after implementation and testing.
- Do not publish a paid plan yet. No verified Firebase project, backend entitlement check, or expiry/revocation mechanism is connected.
- Whop's current standard domestic card fee is 2.7% + $0.30 per successful transaction. A $1.99 monthly transaction would incur about $0.35 in base fees (roughly 17.8%) before international card, currency conversion or optional add-ons. Therefore a very low monthly price is not automatically economical. Test an annual low-cost price only after users confirm backup value.
  - https://whop.com/network/pricing/

## Infrastructure cost notes

- Firestore currently documents a no-cost quota of 1 GiB stored data, 50,000 document reads/day, 20,000 writes/day, 20,000 deletes/day and 10 GiB outbound transfer/month, for one free database per project.
- Exceeding Spark free quotas can stop service until the next cycle unless billing is enabled; do not enable billing or incur costs without explicit approval.
- Managed Firestore backup/PITR/restore/clone features are not included in the free quota. CollectFlow's proposed first version would use ordinary document writes/reads for app-level snapshots, not managed Firestore backup products.
  - https://firebase.google.com/docs/firestore/quotas
  - https://firebase.google.com/docs/projects/billing/firebase-pricing-plans

## Next validation gate

Before making backup a paid feature, recruit 5–8 freelancers/consultants who currently track client invoices manually. Observe them adding a real or anonymized invoice, classifying a blocker, and setting a next action. Ask what they use now, how often they miss follow-ups, and whether cross-device restore is valuable enough to pay for. Do not present the survey statistics as proof that they will buy CollectFlow.

## Current verified platform state (2 January 2027)

- GitHub repository: https://github.com/Riaz9543/CollectFlow-MVP-
- Default branch: main; public; connected GitHub permission includes push.
- Whop product: CollectFlow — Invoice Follow-up & Payment Tracker; visible.
- Only visible Whop variant returned: Free, $0, one-time; member_count 0.
- Whop product membership query returned 0 records.
- No paid backup variant was present in the connected Whop response.
- The app has no hard-coded Firebase project. Its code still contains optional user-supplied Firebase connection UI and Firebase auth/Firestore helpers, but the cloud backup area itself explicitly says the paid backup feature is not enabled. No Whop membership verification is implemented in the client.
- The public app URL could not be independently opened by the web browser in this run; deployment status remains unverified.
