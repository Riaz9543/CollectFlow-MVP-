# CollectFlow — Problem Evidence & Launch Decision

**Review date:** 31 December 2026  
**Decision:** Continue with a narrow, free-first invoice follow-up action desk. Do not build a full accounting platform.

## Problem evidence

1. **Handle, The Voice of the Freelancer 2025** surveyed 1,478 UK-based freelancers, temporary workers and people who hire freelance talent in creative industries. 35% named late payments as the single biggest thing they would change about freelance life. Source: https://www.handlefreelancesolutions.co.uk/app/uploads/2025/03/The-voice-of-the-freelancer-2025.pdf
2. **Ignition, 22 May 2025** surveyed hundreds of US marketing and advertising agencies. 71% said at least one in four invoices is paid late; 56% said payment typically arrives 2 weeks to 2 months after the due date; 84% spend at least 3 to 10+ hours per month chasing late payments. Source: https://www.ignitionapp.com/news/2025-agency-pricing-cashflow-report
3. **Chaser, 2026 Accounts Receivable Report** reports a survey of 300+ accounting and finance professionals globally: 92% say invoices are typically paid after the due date and 76% spend at least three hours weekly managing receivables. This is a vendor-produced report and should be treated as directional, not independent proof. Source: https://www.chaserhq.com/the-2026-accounts-receivable-report
4. **First-hand complaint, r/Entrepreneurs, July 2026** describes 2–3 weeks of silence, reliance on phone reminders, and discovering an invoice still unpaid months later. Source: https://www.reddit.com/r/Entrepreneurs/comments/1uvblj7/following_up_with_clients_on_late_invoices_is/
5. **First-hand discussion, r/Freelancers, October 2026** describes the repeated cycle of waiting, forgetting, discovering overdue invoices, choosing wording and remembering to follow up again. Replies recommend separating silence, warm promises and disputes rather than sending the same reminder to every debtor. Source: https://www.reddit.com/r/Freelancers/comments/1wuua61/freelancers_how_do_you_handle_unpaid_invoices_and/

## Buyer and workflow hypothesis

- **Initial buyer:** solo freelancers, consultants and small creative agencies that issue recurring client invoices but do not need a full finance department.
- **Painful workflow:** identify which unpaid invoices need action today; distinguish no response from a missed promise, missing document, approval delay or dispute; prepare the correct next message; record a next follow-up date.
- **Frequency:** weekly or more often for businesses with several active invoices. Individual frequency and average open-invoice count have not yet been validated with interviews.
- **Impact:** late cash, repeated admin and awkward client conversations. Survey evidence quantifies prevalence and time burden, but does not prove that CollectFlow itself improves collection speed.
- **Current workarounds:** calendar/phone reminders, spreadsheets, email searches, manually resending invoices and generic accounting-software reminders.
- **Willingness to pay:** not yet validated. No paying customer or explicit purchase commitment has been recorded.

## Product choice and competitive gap

Keep the existing small action desk, not an invoice generator or accounting suite. Its narrow distinction is blocker-aware next actions and editable message drafts with the user retaining control. Established AR products such as Chaser and broader billing platforms such as Ignition already cover reminders and receivables workflows; CollectFlow must win on simplicity, low friction and a useful free local mode, not on feature breadth. This differentiation is a hypothesis, not proven superiority.

## Product and release boundary

- Free: local invoice tracking, action recommendations, message drafts, CSV import/export.
- Planned paid upgrade: Firebase cloud backup and restore across devices.
- Cloud backup is disabled until a dedicated Firebase project, strict Firestore rules, server-side Whop entitlement verification and subscription-expiry handling are implemented and tested.
- Do not show or sell a paid cloud-backup variant before the release gate passes.

## Zero-cost customer validation plan

1. Recruit 5–8 freelancers or small agency operators through relevant public communities and personal networks; ask permission before any direct contact.
2. Observe each participant entering 3–5 anonymised invoices and classifying a real payment blocker.
3. Measure time to first useful action, completion rate, whether the next-action recommendation is correct, and whether CSV export is understood.
4. Ask what they currently use, how many invoices are open monthly, and whether cloud backup is worth paying for. Do not lead with a price.
5. Only after the free workflow is useful, test a clearly disclosed low-cost monthly/yearly backup offer. Record explicit purchase intent separately from compliments or sign-ups.

## Launch copy

**CollectFlow — Invoice Follow-up & Payment Action Desk**  
Know which unpaid invoice needs attention, why it is stuck, and what to do next. Track payment blockers, missed promises and follow-up dates; prepare a professional message and keep control of sending it. Start free with local browser storage and CSV backup.

## Assets

- Copy and basic logo artwork can be created from the product identity.
- Authentic screenshots and demo video must be captured from the actual running application; do not use fabricated UI mockups as product evidence.
- Existing user-provided mobile screenshot shows a working mobile view, but its narrow viewport and text wrapping make it unsuitable as the only store gallery image. Capture a clean desktop view and a readable mobile view after browser QA.
