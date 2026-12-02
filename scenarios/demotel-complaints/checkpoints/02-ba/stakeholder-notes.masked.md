# Stakeholder workshop notes (masked and reviewed, synthetic)

> **Synthetic.** Masked with `uv run governance/presidio/mask.py scenarios/demotel-complaints/stakeholder-notes.md`, then **reviewed by the BA**. Presidio missed two kinds of personal data, fixed by hand: the speakers' first names in 6 places (replaced with their roles) and the CRM lead's email address. Data class: 🟢 green.

**Date:** Sunday, workshop 1. **Attendees:** Customer-care director (<PERSON>), call-centre supervisor (<PERSON>), compliance officer, IT CRM lead, FPT BA.

- Customer-care director: the biggest pain is repeat calls. A customer, e.g. <PERSON> on <GCC_PHONE>, called five times about the same billing error last month and each agent started from scratch.
- Call-centre supervisor: agents need to see every previous complaint for the customer on one screen when the call comes in. Today they search the CRM by mobile number and then check a shared Excel file.
- Call-centre supervisor: complaint categories today are billing, network, device, sales, and "other". "Other" is 30% of everything, so the categories are not useful.
- Compliance: the regulator report needs counts by category, channel, and resolution time, plus every complaint over 15 working days with the reason. Today it takes two people three days each month to compile.
- Compliance: we must not show the full national ID on screen; last four digits only. Example in the old system: <AE_EMIRATES_ID> displayed in full, which was an audit finding.
- IT: the CRM has an API but it is rate-limited to 50 requests per second. The SMS gateway is shared with marketing.
- Customer-care director: customers should get an SMS with a reference number when the complaint is logged and when it is resolved. Arabic by default, English if the customer's profile says so.
- Call-centre supervisor: supervisors want an alert when a complaint is 2 working days from breaching the SLA.
- Disagreement: the customer-care director wants social-media complaints in phase 1; IT says the social team's tool has no API. Not decided.
- Action: IT CRM lead to confirm whether the CRM can store a complaint reference (email: <EMAIL_ADDRESS>).
- Refund example raised: refunds above 500 QAR need supervisor approval; customer IBAN <IBAN_CODE> was quoted on the call in full, which should not happen.
