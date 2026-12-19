---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---

# Idea Evaluation: LatePay

## Idea

A reminder assistant for solo freelance translators that tracks invoice due dates and drafts polite follow-up messages. The evaluation is based on the founder's own experience only.

## Evidence

- Founder's personal experience with late payments — reported, not measured.
- No interviews with other translators, no spending data, no counts. `evidence_level: assumptions`.
- Assumption: solo translators lose enough unpaid revenue to pay for a dedicated tool.

## CRITIC

### Kill assumption

If solo translators rarely have overdue invoices, or existing invoicing tools already cover reminders well enough, LatePay has no reason to exist.

### Questions and evidence

| # | Question | Answer | Evidence type |
| --- | ---------- | -------- | --------------- |
| 1 | Who exactly has this problem? | Solo translators with recurring clients. The founder is one; no other names yet. | assumed |
| 2 | What do they do today instead — and does an existing product already solve it? | Spreadsheets, calendar reminders, or manual WhatsApp and Gmail messages; some pay for full invoicing suites they barely use. No specific gap confirmed yet. | assumed |
| 3 | What evidence shows they would pay or switch? | None yet: no interviews, purchase data, or usage. | assumed |

### Open risks

- Overdue-invoice frequency and average value unknown — severity: high
- Existing invoicing suites may already include reminders — severity: high
- Willingness to pay a separate subscription is untested — severity: medium

## MVP (minimum)

- Concierge test: track invoices for 5 translators in a spreadsheet.
- Draft reminder messages for the Navigator to review and send from their own Gmail.
- One check-in call per participant after 30 days.

## Smallest experiment

Recruit 5 available solo translators this week. Ask how many invoices went overdue in the last 90 days, what they do today, and whether they would pay $8 per month for reminders. Pass signal: at least 2 describe recurring overdue invoices not solved by their current tool and agree to join the 30-day concierge test. Fail signal: the kill assumption is confirmed.

## Stack and dependencies

- Spreadsheet and manual message drafts. No app, no Gmail API integration, no database.
- Add a new dependency only if the concierge test passes and manual work becomes the bottleneck.

## What will NOT be built

- No web app, mobile app, or browser extension in v1.
- No Gmail or WhatsApp API integrations or automatic sending.
- No accounting, invoicing, multi-currency, or payment processing.
- No team seats, dashboards, or AI negotiation of payment plans.

## Exit criteria

After 7 days of interviews: at least 2 qualified participants agree to the concierge test, or the kill assumption is confirmed and the idea is re-scored as `REJECTED`.

## Verdict

PIVOT: the problem may be real, but the evidence is entirely assumptions and the approach risks competing with tools translators already use. Run the interview and concierge experiment before writing any code.

## Next step

Run the 5 interviews and record actual answers, then re-run Idea Gatekeeper with the evidence.
