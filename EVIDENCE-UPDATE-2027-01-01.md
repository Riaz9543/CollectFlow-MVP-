# CollectFlow — Evidence Update (1 January 2027)

## Decision

Continue the existing free-first, local-first invoice action desk. Do not pivot to a full invoicing or accounting suite. The problem is well-supported, but willingness to pay for this particular product is still unproven.

## Fresh evidence reviewed on 1 January 2027

- **QuickBooks / Intuit, 2026 Small Business Late Payments Report:** 59% of surveyed businesses say at least some invoices are 30+ days overdue; the average unpaid amount reported is $17,700; 39% say one late payment made it harder to cover payroll or bills. Source: https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/
- **Invoice Simple, The Late Payment Economy (published recently):** average time to payment rises from 19 days for invoices under $1,000 to 59 days for invoices of $50,000 or more; 29% of invoices from small businesses taking online payments remain unpaid 30 days after sending. Source: https://www.invoicesimple.com/reports/late-payment-economy/
- **GoCardless, Small Business Late Payments Benchmark:** non-users spend a reported global median of 5.8 hours/month chasing late payments; country figures vary (US 3.9, UK 6.7, Australia 8.8 hours). Source: https://gocardless.com/guides/posts/late-payments-benchmark-small-business
- **UK Government / YouGov-IFF research (survey of 1,455 businesses, fieldwork 15 Jan–7 Feb 2025):** estimates 28% of UK businesses affected by late payments annually; affected firms spend an average 86 staff hours/year chasing; estimates £26bn outstanding at any given time. Source: https://assets.publishing.service.gov.uk/media/688a089a6478525675738ff9/late_payments_research_impact_on_uk_economy.pdf
- **First-hand freelancer discussion, Reddit, 4–23 October 2026:** contributors describe spreadsheets, calendar reminders, missed follow-ups, difficulty making second/third reminders firm but polite, and preference for approving messages before sending. Source: https://www.reddit.com/r/freelancing/comments/1wuu9xa/freelancers_how_do_you_handle_unpaid_invoices_and/

These samples differ by country, buyer type, question wording and survey sponsor; do not combine their percentages into a single market estimate. Some reports are vendor-sponsored and may have commercial bias.

## Competitive reality

- **Chaser:** purpose-built receivables automation, accounting integrations, automated reminders and dispute/payment-query management. Its published pricing page currently shows a US Compact tier from $259/month (regional prices differ). Source: https://www.chaserhq.com/chaser-pricing
- **Ignition:** proposals, contracts, invoicing, automated billing and payment collection; published US Solo pricing is $39/month. Source: https://www.ignitionapp.com/pricing
- **Workaround:** a spreadsheet plus calendar reminders remains a credible zero-cost substitute, as described in the October 2026 freelancer discussion above.

CollectFlow cannot claim a feature advantage over these established systems. Its plausible wedge is a simpler, no-account local action desk for small operators who do not want an integrated finance platform. The free tier is therefore important. Paid Firebase backup is a convenience upgrade, not the core painkiller, and should not be implemented until users demonstrate that cross-device continuity matters enough to pay.

## Buyer and workflow hypothesis

Initial segment: freelancers, consultants and small creative agencies with several unpaid client invoices and no dedicated receivables employee.

Workflow: review unpaid invoices → identify the actual blocker → choose a next action → prepare a human-reviewed message → set the next follow-up date. Weekly use is plausible for active operators but must be measured in interviews.

Current alternatives: spreadsheets, phone/calendar reminders, searching email threads, accounting-platform reminders and manual re-sending of invoices.

Willingness to pay: **not validated**. No customer interview, purchase commitment or paid customer is claimed by this document.

## Next validation gate

Recruit 5–8 suitable operators through public freelancer/agency communities and voluntary contacts. Ask about their last real overdue invoice, the exact tracking method, follow-up frequency, missed follow-ups, time spent, and what breaks when changing devices. Observe them using CollectFlow with anonymised records. Ask about backup value only after they have used the free workflow. Record explicit willingness-to-pay separately from positive feedback.

Success gate before building paid backup: at least 3 of 5 observed users independently complete the core workflow, at least 2 report that cross-device backup solves a real current problem, and at least 1 gives an explicit, non-hypothetical purchase commitment at a stated price. This is a decision threshold, not a forecast.

## Cost and release constraints

The current local-first application has no required hosting, database or API cost for its core features. Firebase introduces potential usage and operational costs; verify the selected project's current free quota and pricing before enabling it. Never hard-code service-account credentials or rely on client-side Whop flags. Paid access requires server-side entitlement verification and expiry/cancellation handling.

## Next engineering checks

- Verify current live deployment rather than treating a GitHub Pages URL as proof.
- Run browser QA on mobile and desktop, especially add/edit/delete, CSV round-trip, date validation, multi-currency display and persistence.
- Keep Firebase disabled until a dedicated project and user-scoped Firestore rules are tested.
- Do not publish or charge for cloud backup before end-to-end entitlement tests pass.
