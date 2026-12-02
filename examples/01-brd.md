# Business Requirements Document: DemoTel complaint tracking

| Field | Value |
| --- | --- |
| Client / business unit | DemoTel (fictional GCC mobile operator), customer care |
| Version | 0.1 (draft) |
| Author (BA) | FPT BA (workshop demo) |
| Date | 2026-12-01 |
| Status | Draft |
| Data class | 🟢 green (synthetic workshop scenario, see governance/README.md) |

> Drafted with the `ba-brd-interview` workflow after two interview rounds (problem and goal; stakeholders and users). The BA stopped the interview there. Everything not covered by the interview, the kick-off request or the masked Workshop 1 notes is marked `[OPEN]`. Transcript: [brd-interview-log.md](brd-interview-log.md).

## 1. Executive summary

DemoTel receives about 18,000 complaints a month through the call centre, the mobile app, branches and social media, and tracks them in spreadsheets and email. As a result it misses SLA deadlines, cannot tell the telecom regulator how many complaints it closed on time, and customers repeat their story on every call. The customer-care director wants one complaint-tracking capability across all channels, with SLA alerts and a monthly regulator report. Phase 1 must go live before the next regulatory reporting cycle, in about four months. The measurable benefit has not been set yet: `[OPEN]` Q-01.

## 2. Business context

### 2.1 Problem statement

- Complaints arrive through four channels and are tracked in spreadsheets and email (BA interview, 2026-12-01; Kick-off request).
- SLA deadlines are missed, and DemoTel cannot tell the regulator how many complaints were closed on time (Kick-off request).
- Customers repeat their story on every call. One customer called five times about the same billing error last month, and each agent started from scratch (BA interview, 2026-12-01; Workshop 1 notes, line 7).
- Agents search the CRM by mobile number and then check a shared Excel file (Workshop 1 notes, line 8).
- "Other" is 30% of all complaints, so the categories are not useful (Workshop 1 notes, line 9).
- Compiling the monthly regulator report takes two people three days (BA interview, 2026-12-01; Workshop 1 notes, line 10).
- Volume: about 18,000 complaints a month, peaking after the billing runs on the 1st and 15th and after network incidents (BA interview, 2026-12-01; Kick-off request).

### 2.2 Business objectives

| ID | Objective | Measure of success | Target |
| --- | --- | --- | --- |
| BO-01 | Track every complaint from all channels in one place | `[OPEN]` | `[OPEN]` Q-01 (no target given by the sponsor) |
| BO-02 | Meet regulator acknowledgement and resolution deadlines | `[OPEN]` | `[OPEN]` Q-01 |
| BO-03 | Report on-time closure to the regulator every month without manual compilation | `[OPEN]` | `[OPEN]` Q-01 |
| BO-04 | Stop customers having to repeat their story | `[OPEN]` | `[OPEN]` Q-01 |
| BO-05 | Go live with phase 1 before the next regulatory reporting cycle | Phase 1 live | About four months from the request; exact date `[OPEN]` Q-17 |

### 2.3 Background and drivers

- **Regulatory.** As stated in the kick-off: "The telecom regulator requires complaints to be acknowledged within 1 working day and resolved within 15 working days, with escalation to the regulator possible after that. Working week is Sunday to Thursday." `[OPEN] confirm with compliance` (Q-05). No law or article has been named, and this BRD names none.
- **Timing.** Phase 1 must go live before the next regulatory reporting cycle, in about four months (BA interview, 2026-12-01).
- **Audit.** Showing the full national ID on screen in the old system was an audit finding (Workshop 1 notes, line 11).

## 3. Stakeholders and users

| Stakeholder / role | Interest | Involvement | Source of confirmation |
| --- | --- | --- | --- |
| Customer-care director | Fewer repeat calls; SMS updates for customers; social media in phase 1 | Sponsor | BA interview, 2026-12-01; Workshop 1 notes, lines 7, 13, 15 |
| BRD approver | Sign-off of this BRD | Approver | `[OPEN]` Q-02 |
| Call-centre supervisor | Complaint history on one screen; useful categories; SLA alerts | User / consulted | Workshop 1 notes, lines 8, 9, 14 |
| Compliance officer | Regulator report; masking of national ID | User / consulted | Workshop 1 notes, lines 10, 11 |
| IT CRM lead | CRM API limits; storing complaint reference in the CRM | Consulted | Workshop 1 notes, lines 12, 16 |
| Telecom regulator | Receives the monthly report; deadlines for acknowledgement and resolution | External (receives report) | Kick-off request |
| FPT BA | Author of this BRD | Author | Workshop 1 notes, line 5 |

### 3.1 User groups

| User group | Description | Approx. number | Channel (web, mobile, branch, API) | Language (EN / AR) |
| --- | --- | --- | --- | --- |
| Call-centre agents | Handle complaints by phone (call centre is 60% of complaints); use the CRM all day | `[OPEN]` Q-03 | Call centre; CRM | AR and EN (interfaces bilingual, Kick-off request) |
| Call-centre supervisors | Oversee complaints and SLA | `[OPEN]` Q-03 | Call centre; CRM | AR and EN |
| Compliance officer | Produces the regulator report | `[OPEN]` | `[OPEN]` | AR and EN |
| Branch staff | Handle complaints raised in branches (10%) | `[OPEN]` | Branch | AR and EN |
| Customers (mobile app) | Raise complaints in the app (25%) | `[OPEN]` | Mobile app (iOS and Android) | Mostly AR, also EN. RTL layout implication for the app |
| Social-media team | Separate team handling social-media complaints (5%) | `[OPEN]` | Social media; own tool with no API (Workshop 1 notes, line 15) | `[OPEN]` |

Phase 1 inclusion of the social-media team is undecided (Q-04).

## 4. Scope

Round 3 (scope) was not run. The lists below come only from the kick-off request and the notes.

### 4.1 In scope

- One complaint-tracking capability across channels: call centre, mobile app and branches (Kick-off request).
- SLA alerts (Kick-off request; Workshop 1 notes, line 14).
- A monthly regulator report (Kick-off request; Workshop 1 notes, line 10).
- Social media: `[OPEN]` Q-04. The sponsor wants it in phase 1; IT says the social team's tool has no API. Not decided (Workshop 1 notes, line 15).

### 4.2 Out of scope

- `[OPEN]` Q-17. Nothing has been confirmed as out of scope.
- Phase 2 ideas: `[OPEN]` Q-17.
- Refund handling: `[OPEN]` Q-09 (a refund rule was raised in Workshop 1, line 17, but its scope was not discussed).

## 5. Current process (as-is)

From the inputs only; the step-by-step walk-through (Round 4) was not run.

- Complaints come in through the call centre, the app, branches and social media, and are tracked in spreadsheets and email (BA interview, 2026-12-01).
- When a customer calls, the agent searches the CRM by mobile number and then checks a shared Excel file (Workshop 1 notes, line 8).
- Each agent starts from scratch when the same customer calls again (Workshop 1 notes, line 7).
- Two people spend three days each month compiling the regulator report (Workshop 1 notes, line 10).

Process map: `03-process-maps.md` not yet produced. `[OPEN]` Q-17.

## 6. Future process (to-be)

`[OPEN]` Q-17. Not discussed. The kick-off request describes the target only at capability level: all channels in one complaint-tracking capability, SLA alerts, and a monthly regulator report. Process map `03-process-maps.md` not yet produced.

## 7. Business requirements

| ID | Requirement | Priority (MoSCoW) | Source | Rationale |
| --- | --- | --- | --- | --- |
| BR-001 | The business needs to record and track every complaint from every in-scope channel in one place. | Must | Kick-off request; BA interview, 2026-12-01 | Complaints are scattered across spreadsheets and email |
| BR-002 | The business needs agents to see a customer's previous complaints when the customer contacts them, so the customer does not repeat their story. | `[OPEN]` (A-04) | Kick-off request; Workshop 1 notes, lines 7, 8 | Repeat calls are the director's biggest pain |
| BR-003 | The business needs to meet the regulator's acknowledgement and resolution deadlines and be warned before a deadline is breached. | Must | Kick-off request; Workshop 1 notes, line 14 | SLA deadlines are missed today |
| BR-004 | The business needs to produce the monthly regulator report without manual compilation. | Must | Kick-off request; Workshop 1 notes, line 10; BA interview, 2026-12-01 | Two people spend three days a month on it; on-time closure cannot be reported |
| BR-005 | The business needs complaint categories that describe complaints usefully. | `[OPEN]` (A-04) | Workshop 1 notes, line 9 | "Other" is 30% of complaints; the report needs counts by category (line 10) |
| BR-006 | The business needs customers to be told by SMS, with a reference number, when their complaint is logged and when it is resolved. | `[OPEN]` (A-04) | Workshop 1 notes, line 13 | Customers are not kept informed today |
| BR-007 | The business needs to stop exposing customer identity numbers on screen. | `[OPEN]` (A-04) | Workshop 1 notes, line 11 | Showing the full national ID was an audit finding |

## 8. Functional requirements

| ID | Requirement | Traces to | Priority | Acceptance criteria (summary) |
| --- | --- | --- | --- | --- |
| FR-001 | The system shall let a call-centre agent log a complaint for a customer. | BR-001 | Must | An agent logs a complaint; it is saved with the customer, channel "call centre", category and description, and appears in the complaint list. |
| FR-002 | The system shall let branch staff log a complaint for a customer. [ASSUMPTION] A-03 | BR-001 | Must | A branch user logs a complaint; it is saved with channel "branch". |
| FR-003 | The system shall let a customer submit a complaint in the mobile app (iOS and Android). | BR-001 | Must | A customer submits a complaint in the app on iOS and on Android; it is saved with channel "mobile app". |
| FR-004 | The system shall give every complaint a unique reference number when it is logged. | BR-001, BR-006 | Must | Two complaints logged at the same moment receive different reference numbers; the number is shown to the user who logged it. |
| FR-005 | The system shall record the channel each complaint came through. | BR-001, BR-004 | Must | Every saved complaint has exactly one channel from the agreed list (call centre, mobile app, branch; social media `[OPEN]` Q-04). |
| FR-006 | The system shall find a customer's complaints by mobile number. | BR-002 | `[OPEN]` | Searching a mobile number returns every complaint for that customer and no other customer's complaints. |
| FR-007 | The system shall show all of a customer's previous complaints on one screen, with their status. | BR-002 | `[OPEN]` | For a test customer with 5 previous complaints across 2 channels, all 5 are shown on one screen with status, without opening another tool. |
| FR-008 | The system shall record each complaint's status and the date and time of acknowledgement and resolution. | BR-003, BR-004 | Must | Acknowledging and resolving a complaint stores the two timestamps; the full status list is `[OPEN]` Q-17. |
| FR-009 | The system shall calculate each complaint's acknowledgement due date and resolution due date in working days, Sunday to Thursday. | BR-003 | Must | For a complaint logged on a Thursday, Friday and Saturday are not counted towards either due date; the resolution due date is 15 working days after logging. Holiday handling `[OPEN]` Q-08. |
| FR-010 | The system shall alert call-centre supervisors when a complaint is 2 working days from breaching its SLA. | BR-003 | Must | A complaint reaching 2 working days before its resolution due date triggers one alert to supervisors on that working day; a resolved complaint triggers none. Which SLA and how supervisors are alerted `[OPEN]` Q-10. |
| FR-011 | The system shall send the customer an SMS with the complaint reference number when the complaint is logged. | BR-006 | `[OPEN]` | Logging a complaint sends one SMS containing that complaint's reference number to the customer's mobile number. |
| FR-012 | The system shall send the customer an SMS when the complaint is resolved. | BR-006 | `[OPEN]` | Resolving a complaint sends one SMS, including the reference number, to the customer's mobile number. |
| FR-013 | The system shall send customer SMS in Arabic, or in English when the customer's profile says English. | BR-006 | `[OPEN]` | A customer with no language preference receives Arabic; a customer whose profile says English receives English. |
| FR-014 | The system shall require each complaint to have a category from the agreed category list. | BR-005, BR-004 | `[OPEN]` | A complaint cannot be saved without a category from the agreed list. The list itself is `[OPEN]` Q-07. |
| FR-015 | The system shall record the reason for every complaint that is open longer than 15 working days. [ASSUMPTION] A-02 | BR-004, BR-003 | Must | A complaint passing 15 working days cannot be resolved without a reason recorded. |
| FR-016 | The system shall produce the monthly regulator report with counts of complaints by category, channel and resolution time. | BR-004 | Must | For a test month with known complaints, the report counts match the source records for every category, channel and resolution-time band. Resolution-time bands and format `[OPEN]` Q-16. |
| FR-017 | The system shall show, in the monthly regulator report, how many complaints were closed on time. | BR-004 | Must | For a test month, the on-time count equals the number of complaints resolved within 15 working days. |
| FR-018 | The system shall list, in the monthly regulator report, every complaint over 15 working days with its reason. | BR-004 | Must | Every test complaint over 15 working days in the month appears in the list with its recorded reason; none under 15 appear. |
| FR-019 | The system shall display only the last four digits of a customer's national ID or residence permit number on screen. | BR-007 | Must | On every screen that shows the customer's ID number, only the last four digits are visible. |

## 9. Non-functional requirements

| ID | Category | Requirement | Measure | Traces to |
| --- | --- | --- | --- | --- |
| NFR-001 | Performance | Response time for logging a complaint and showing complaint history | `[OPEN]` Q-11 | BR-001, BR-002 |
| NFR-002 | Availability | Service hours and availability | `[OPEN]` Q-11 | BR-001 |
| NFR-003 | Security | Customer national ID or residence permit number masked on screen | Last four digits only, on 100% of screens (Workshop 1 notes, line 11). Other security needs `[OPEN]` Q-13 | BR-007 |
| NFR-004 | Data residency and privacy | Data hosted in-country | In-country hosting (Kick-off request). Country, processing location and applicable law `[OPEN] confirm with compliance` Q-14 | BR-001 |
| NFR-005 | Accessibility | Accessibility standard for agent screens and the app | `[OPEN]` Q-12 | BR-001 |
| NFR-006 | Localisation | Interfaces in Arabic and English, with right-to-left layout for Arabic | Both languages on all user interfaces (Kick-off request). Hijri / Gregorian dates `[OPEN]` Q-19 | BR-001, BR-006 |
| NFR-007 | Audit and logging | What is logged, who can see it, how long it is kept | `[OPEN]` Q-13 | BR-004, BR-007 |
| NFR-008 | Capacity | Handle the monthly complaint volume including peaks | About 18,000 complaints a month (Kick-off request). Peak rate after billing runs on the 1st and 15th and after network incidents `[OPEN]` Q-11 | BR-001 |
| NFR-009 | Integration | Stay within the CRM API rate limit | No more than 50 requests per second to the CRM API (Workshop 1 notes, line 12) | BR-002 |

## 10. Business rules

| ID | Rule | Example | Source |
| --- | --- | --- | --- |
| RULE-01 | A complaint must be acknowledged within 1 working day. `[OPEN] confirm with compliance` Q-05 | `[OPEN]` start of the clock (logging time, cut-off) Q-08 | Kick-off request |
| RULE-02 | A complaint must be resolved within 15 working days; escalation to the regulator is possible after that. `[OPEN] confirm with compliance` Q-05 | A complaint not resolved after 15 working days can be escalated to the regulator | Kick-off request |
| RULE-03 | The working week is Sunday to Thursday. | Friday and Saturday are not working days. Public holidays `[OPEN]` Q-08 | Kick-off request |
| RULE-04 | Supervisors are alerted when a complaint is 2 working days from breaching the SLA. | Which SLA (acknowledgement or resolution) `[OPEN]` Q-10 | Workshop 1 notes, line 14 |
| RULE-05 | Customer SMS are in Arabic by default, English if the customer's profile says so. | Profile language English → English SMS | Workshop 1 notes, line 13 |
| RULE-06 | Only the last four digits of the national ID or residence permit number may be shown on screen. | Full number shown in the old system was an audit finding | Workshop 1 notes, line 11 |
| RULE-07 | Refunds above 500 QAR need supervisor approval. Whether refunds are in scope `[OPEN]` Q-09 | A refund of more than 500 QAR waits for supervisor approval | Workshop 1 notes, line 17 |

## 11. Data requirements

Structure only. Round 8 was not run; entities below are those named in the inputs.

| Entity | Key fields named in the inputs | Owner | Source |
| --- | --- | --- | --- |
| Customer | Mobile number; national ID or residence permit number (display last four digits only); preferred language | CRM is the customer master; owner `[OPEN]` Q-15 | Kick-off request; Workshop 1 notes, lines 11, 13 |
| Complaint | Reference number; channel; category; status; logged, acknowledged and resolved dates; reason if over 15 working days | `[OPEN]` | Workshop 1 notes, lines 9, 10, 13 |
| Customer notification (SMS) | Complaint reference; event (logged / resolved); language | `[OPEN]` | Workshop 1 notes, line 13 |

- Whether the CRM can store the complaint reference: `[OPEN]` Q-06 (Workshop 1 notes, line 16).
- Retention period: `[OPEN]` Q-13.
- Whether IBAN or other payment data is captured at all: `[OPEN]` Q-09. Workshop 1 notes, line 17, say a customer IBAN was quoted in full on a call, which should not happen.

## 12. Integrations and interfaces

| System | Direction | Purpose | Owner | Known constraints |
| --- | --- | --- | --- | --- |
| CRM (customer master) | `[OPEN]` | Customer data; agents use it all day; possibly store complaint reference | `[OPEN]` Q-15 | API rate-limited to 50 requests per second (line 12); can it store a complaint reference `[OPEN]` Q-06 |
| SMS gateway | Outbound | Customer SMS on logging and resolution | `[OPEN]` Q-15 | Shared with marketing (line 12); impact `[OPEN]` Q-18 |
| Mobile app (iOS and Android) | Inbound | Customers raise complaints | `[OPEN]` Q-15 | Used mostly in Arabic |
| Billing system | `[OPEN]` | `[OPEN]` Q-15 (listed as an existing system; billing errors drive complaints) | `[OPEN]` | `[OPEN]` |
| Social-media team's tool | `[OPEN]` | Social-media complaints, if in phase 1 | `[OPEN]` | No API (line 15); phase 1 `[OPEN]` Q-04 |

## 13. Reporting requirements

Monthly regulator report (Kick-off request; Workshop 1 notes, line 10):

- Counts of complaints by category, by channel and by resolution time (FR-016).
- How many complaints were closed on time (FR-017; Kick-off request).
- Every complaint over 15 working days, with the reason (FR-018).
- Format, delivery method and resolution-time bands: `[OPEN]` Q-16.

Other reports: `[OPEN]`.

## 14. Assumptions

| ID | Assumption | Impact if wrong | Owner to confirm |
| --- | --- | --- | --- |
| A-01 | The "SLA" in the supervisor alert (Workshop 1 notes, line 14) means the 15-working-day resolution deadline. | FR-010 alerts on the wrong deadline | Call-centre supervisor |
| A-02 | The reason for a complaint over 15 working days is recorded in the system by the person handling it (the report needs the reason, line 10). | FR-015 not needed, or reason comes from elsewhere | Compliance officer |
| A-03 | Branch staff log branch complaints directly in the new capability (branch staff are a user group). | FR-002 changes or is dropped | Customer-care director |
| A-04 | Priority "Must" is given only to what the director's request names: all channels in one place, SLA alerts, the monthly regulator report. Other priorities are `[OPEN]`. | Phase 1 scope too small or too large | Customer-care director |

## 15. Constraints and dependencies

- Phase 1 go-live before the next regulatory reporting cycle, about four months (Kick-off request; BA interview, 2026-12-01).
- Data must be hosted in-country (Kick-off request).
- CRM API limited to 50 requests per second (Workshop 1 notes, line 12).
- SMS gateway shared with marketing (Workshop 1 notes, line 12).
- Social team's tool has no API (Workshop 1 notes, line 15).
- Dependency: IT CRM lead to confirm whether the CRM can store a complaint reference (Workshop 1 notes, line 16; Q-06).
- Budget and mandated technology: `[OPEN]` Q-17.

## 16. Risks

Likelihood and impact were not discussed; they are `[OPEN]` for the sponsor to rate.

| ID | Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| RSK-01 | Phase 1 misses the regulatory reporting cycle (about four months). | `[OPEN]` | `[OPEN]` | Settle scope (Q-04, Q-17) early |
| RSK-02 | Social media cannot be integrated because the social team's tool has no API. | `[OPEN]` | `[OPEN]` | Decide phase 1 scope (Q-04) |
| RSK-03 | Peak volumes after billing runs and network incidents hit the CRM API limit of 50 requests per second. | `[OPEN]` | `[OPEN]` | Get the peak rate (Q-11) and check against the limit |
| RSK-04 | Customer SMS are delayed because the SMS gateway is shared with marketing. | `[OPEN]` | `[OPEN]` | Confirm with IT (Q-18) |
| RSK-05 | Without a measurable target, the sponsor cannot judge success. | `[OPEN]` | `[OPEN]` | Sponsor to set targets (Q-01) |
| RSK-06 | Category reporting stays unhelpful if the new category list is not agreed. | `[OPEN]` | `[OPEN]` | Agree the list (Q-07) |

## 17. Open questions

| ID | Question | Raised by | Owner | Due | Answer |
| --- | --- | --- | --- | --- | --- |
| Q-01 | What are the measurable success targets for phase 1? (BA: "I don't know. The director hasn't given us a target yet.") | BA interview, 2026-12-01 | Customer-care director (sponsor) | `[OPEN]` | |
| Q-02 | Who signs off this BRD? | BA interview, 2026-12-01 | Customer-care director (sponsor) | `[OPEN]` | |
| Q-03 | How many call-centre agents and supervisors will use the capability? | BA interview, 2026-12-01 | Call-centre supervisor | `[OPEN]` | |
| Q-04 | Are social-media complaints in phase 1, given the social team's tool has no API? | Workshop 1 notes, line 15 | Customer-care director, with IT CRM lead | `[OPEN]` | |
| Q-05 | Confirm the regulator rules as stated: acknowledge within 1 working day, resolve within 15 working days, escalation after that, and the report contents. | Kick-off request | Compliance officer | `[OPEN]` | |
| Q-06 | Can the CRM store a complaint reference? | Workshop 1 notes, line 16 | IT CRM lead | `[OPEN]` | |
| Q-07 | What category list replaces today's billing, network, device, sales and "Other"? | Workshop 1 notes, line 9 | Call-centre supervisor | `[OPEN]` | |
| Q-08 | How are working days counted: public holidays, and when does the clock start? | BA (draft) | Compliance officer | `[OPEN]` | |
| Q-09 | Are refunds in scope? Is IBAN or other payment data captured? | Workshop 1 notes, line 17 | Customer-care director, with compliance officer | `[OPEN]` | |
| Q-10 | Does the 2-working-day alert apply to acknowledgement, resolution or both, and how should supervisors receive it? | Workshop 1 notes, line 14 | Call-centre supervisor | `[OPEN]` | |
| Q-11 | What are the response-time, availability and peak-volume figures? | BA (draft) | Customer-care director, with IT CRM lead | `[OPEN]` | |
| Q-12 | Which accessibility standard applies? | BA (draft) | Customer-care director | `[OPEN]` | |
| Q-13 | What must be audited and logged, and what is the retention period? | BA (draft) | Compliance officer | `[OPEN]` | |
| Q-14 | In which country must data be hosted and processed, and which rules apply? `[OPEN] confirm with compliance` | Kick-off request | Compliance officer | `[OPEN]` | |
| Q-15 | Who owns each system (CRM, SMS gateway, mobile app, billing), and what does the billing system exchange with complaints? | BA (draft) | IT CRM lead | `[OPEN]` | |
| Q-16 | What format, delivery method and resolution-time bands does the regulator report need? | Workshop 1 notes, line 10 | Compliance officer | `[OPEN]` | |
| Q-17 | Interview rounds 3 to 9 not run: in / out / phase 2 scope, as-is and to-be process, complaint statuses, exact go-live date, budget, mandated technology. | BA interview, 2026-12-01 | FPT BA, with customer-care director | `[OPEN]` | |
| Q-18 | Does sharing the SMS gateway with marketing limit complaint SMS? | Workshop 1 notes, line 12 | IT CRM lead | `[OPEN]` | |
| Q-19 | Are Hijri or Gregorian dates needed on screens and in the regulator report? | BA (draft) | Compliance officer | `[OPEN]` | |

## 18. Glossary

| Term | Meaning |
| --- | --- |
| SLA | The deadlines to acknowledge (1 working day) and resolve (15 working days) a complaint, as stated in the kick-off. `[OPEN]` Q-05 |
| Working day | Sunday to Thursday. Holidays `[OPEN]` Q-08 |
| CRM | DemoTel's customer master system, used by agents all day |
| Reference number | Unique number given to a complaint when logged and sent to the customer by SMS |
| "Other" | Today's catch-all complaint category, 30% of complaints |
| Channel | Where a complaint came from: call centre, mobile app, branch, social media |

## 19. Approval

| Name | Role | Decision | Date |
| --- | --- | --- | --- |
| `[OPEN]` | Approver `[OPEN]` Q-02 | | |
| `[OPEN]` | Customer-care director (sponsor) | | |

---

## Self-review (ba-brd-interview, Step 3)

| Check | Result |
| --- | --- |
| Every FR traces to a BR | ✅ FR-001 to FR-019 all trace to BR-001 to BR-007 |
| Every FR has a testable acceptance criterion | ✅ with caveats: FR-010, FR-014 and FR-016 depend on open answers (Q-10, Q-07, Q-16) to be fully testable |
| NFRs have numbers, not adjectives | ⚠️ NFR-003, NFR-008 (volume) and NFR-009 have numbers; NFR-001, 002, 005, 007 and the peak rate are `[OPEN]` (Q-11, Q-12, Q-13) |
| No requirement describes a solution instead of a need | ⚠️ SMS (FR-011 to FR-013) and "one screen" (FR-007) are as the stakeholders stated them, not chosen by the BA. No dashboard requirement |
| Assumptions are marked and listed | ✅ A-01 to A-04, marked inline and listed in section 14 |
| No invented facts, names, figures, or regulations | ✅ Every figure comes from the interview, the request or the notes. No target set (Q-01). Regulator named only as "telecom regulator"; no law or article |
| Open questions have an owner | ✅ Q-01 to Q-19 each have a role as owner |
| No personal data in the document | ✅ Roles only; masked tokens from the notes not copied |

## Hand-over to the BA

**Three most important open questions for stakeholders**

1. **Q-01** Success targets: the sponsor has not set any. Without them, BO-01 to BO-04 cannot be measured.
2. **Q-04** Social media in phase 1: the sponsor wants it, IT says the tool has no API. It changes scope, FR-005 and the user groups.
3. **Q-05** Confirm the regulator rules (1 and 15 working days, escalation, report contents) with compliance. FR-009, FR-010, FR-015 to FR-018 and RULE-01/02 all depend on them.

**Requirements I am least confident about**

- **FR-010** (supervisor alert): it is unclear which SLA it applies to and how supervisors are alerted (A-01, Q-10).
- **FR-015** (reason for over-15-day complaints): inferred from the report needing a reason, not stated as a system need (A-02).
- **FR-002** (branch staff log complaints): inferred from branch staff being a user group (A-03).
- **FR-009** (due dates): the start of the clock and holiday handling are not defined (Q-08).

**Next step:** review this draft with the customer-care director and the compliance officer, close Q-01, Q-04 and Q-05, and continue interview rounds 3 to 9. Then run `ba-brd-to-stories`, or hand to the architect for `sa-brd-to-hld`.
