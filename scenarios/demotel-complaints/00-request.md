# Sample feature: DemoTel complaint tracking

> **Synthetic scenario for the workshop.** DemoTel is a fictional GCC mobile operator. All names, numbers, and figures are invented. Data class: 🟢 green.

## The request (as received from the client's customer-care director)

> Our customers complain through the call centre, the app, branches, and social media, and we track it all in spreadsheets and emails. We miss SLA deadlines, we can't tell the regulator how many complaints we closed on time, and customers have to repeat their story every time they call. We want one complaint-tracking capability across all channels, with SLA alerts and a monthly regulator report. Phase 1 should go live before the next regulatory reporting cycle, in about four months.

## What we know (from the kick-off call)

- About 18,000 complaints a month; peaks after billing runs (the 1st and the 15th) and after network incidents.
- Channels: call centre (60%), mobile app (25%), branches (10%), social media (5%, handled by a separate team).
- The telecom regulator requires complaints to be acknowledged within 1 working day and resolved within 15 working days, with escalation to the regulator possible after that. Working week is Sunday to Thursday. *(Synthetic rule for the exercise.)*
- Customers identify themselves with their mobile number and national ID or residence permit.
- Existing systems: a CRM (customer master), a billing system, an SMS gateway, and the mobile app (iOS and Android). Agents use the CRM all day.
- Interfaces must be bilingual (Arabic and English). The app is used mostly in Arabic.
- Data must be hosted in-country.

