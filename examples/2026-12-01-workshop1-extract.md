# Workshop 1 extract: DemoTel complaints

> Real run of the `ba-notes-to-requirements` workflow on 2026-12-01. **Synthetic** data, class 🟢 green.
> Source: `scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md` (masked with Presidio, reviewed by the BA; Step 0 confirmed). `L` = line in that file.
> No BRD yet, so every candidate requirement is **New**. All IDs are temporary until merged into `01-brd.md`.

## Candidate requirements

| ID | Requirement | Source | BRD status |
| --- | --- | --- | --- |
| N-01 | Agents see every previous complaint for the customer on one screen when the call comes in (replaces CRM search by mobile plus a shared Excel file; pain point: repeat calls where each agent starts from scratch). | L7, L8 | New |
| N-02 | Rework the complaint categories; "Other" is 30% of all complaints, so today's list is not useful. | L9 | New |
| N-03 | Produce the monthly regulator report: counts by category, channel and resolution time, plus every complaint over 15 working days with its reason (today two people, three days each month). | L10 | New |
| N-04 | Show only the last four digits of the national ID on screen. | L11 | New |
| N-05 | Send the customer an SMS with a reference number when the complaint is logged and when it is resolved. | L13 | New |
| N-06 | Alert supervisors when a complaint is 2 working days from breaching the SLA. | L14 | New |
| N-07 | Take in social-media complaints in phase 1 (disputed, see Q-01). | L15 | New |
| N-08 | Stop the full customer IBAN being quoted on the call. | L17 | New |

## Business rules

| ID | Rule | Source |
| --- | --- | --- |
| RL-01 | Every complaint open more than 15 working days goes in the regulator report with the reason. | L10 |
| RL-02 | National ID on screen: last four digits only. | L11 |
| RL-03 | SMS language: Arabic by default; English if the customer's profile says so. | L13 |
| RL-04 | SMS triggers: complaint logged, complaint resolved. Both carry the reference number. | L13 |
| RL-05 | Supervisor alert fires 2 working days before SLA breach. | L14 |
| RL-06 | Refunds above 500 QAR need supervisor approval. | L17 |

## Decisions

| ID | Decision | Source |
| --- | --- | --- |
| — | No decisions were recorded. The one scope question raised was explicitly "Not decided". | L15 |

## Open questions

| ID | Question | Raised by | Source |
| --- | --- | --- | --- |
| Q-01 | Are social-media complaints in phase 1? Customer-care director wants them; IT says the social team's tool has no API. | Customer-care director / IT | L15 |
| Q-02 | Can the CRM store a complaint reference? | IT CRM lead (action owner) | L16 |

## Actions

| ID | Action | Owner | Due | Source |
| --- | --- | --- | --- | --- |
| ACT-01 | Confirm whether the CRM can store a complaint reference. | IT CRM lead | [OPEN] | L16 |

## Risks and assumptions

| ID | Risk or dependency | Source |
| --- | --- | --- |
| R-01 | CRM API is rate-limited to 50 requests per second; every CRM integration depends on it. | L12 |
| R-02 | SMS gateway is shared with marketing; complaint SMS (N-05) depends on it. | L12 |
| R-03 | Social team's tool has no API; blocks N-07 as stated. | L15 |
| R-04 | Full national ID display was a previous audit finding; repeating it is a compliance risk. | L11 |
| R-05 | Full IBAN was quoted on a call; personal-data exposure in current practice. | L17 |

Assumptions: none stated in the notes.

## Conflicts and gaps needing a decision (highest impact first)

1. **Social media in phase 1 (Q-01, N-07, R-03), L15.** Director wants it; IT says no API. Changes phase-1 scope. Needs a decision owner.
2. **Complaint reference has no confirmed home (N-05, Q-02), L13 vs L16.** Both SMS messages need a reference number, but CRM storage is unconfirmed.
3. **SLA is not defined (N-06, RL-05), L14.** The alert depends on an SLA length and a working-day calendar; neither is stated. L10's 15 working days is a reporting threshold, not stated as the SLA.
4. **New category list not defined (N-02), L9.** The regulator report (N-03, L10) counts by category, so it depends on this.
5. **Channels not listed (N-03), L10.** The report counts by channel, but the notes do not say which channels exist.
6. **Shared SMS gateway (R-02), L12 vs L13.** Priority and capacity for complaint SMS versus marketing traffic are unknown.
7. **Refunds in scope? (RL-06, N-08), L17.** Raised as an example; unclear whether refund approval is part of this solution.

## Suggested questions for the next meeting

1. Who decides social media for phase 1, and by when? (Q-01)
2. What is the complaint SLA, and which calendar defines a working day? (gap 3)
3. What should replace the current categories, and who owns the list? (gap 4)
4. Which complaint channels must the regulator report cover? (gap 5)
5. If the CRM cannot store the reference, where should it live? (Q-02)
6. Can complaint SMS take priority over marketing on the shared gateway? (gap 6)
7. Is refund approval in scope for this project? (gap 7)

## Next step

Tell me which items to accept (for example "N-01 to N-06, RL-01 to RL-05") and I will merge them into `work/demotel-complaints/01-brd.md` with permanent `FR-`, `BR-`, `Q-` and `RSK-` IDs. Nothing is merged until you choose.
