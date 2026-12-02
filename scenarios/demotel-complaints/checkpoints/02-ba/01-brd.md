# Business Requirements Document: DemoTel complaint tracking

> **Synthetic.** DemoTel is a fictional GCC mobile operator. Every name, number and figure is invented. Workshop checkpoint for session 02.

| Field | Value |
| --- | --- |
| Client / business unit | DemoTel, Customer Care |
| Version | 0.2 (draft) |
| Author (BA) | FPT BA |
| Date | 2026-11-26 |
| Status | In review |
| Data class | 🟢 green (synthetic) |

**Sources.** "Request" = `scenarios/demotel-complaints/00-request.md` (client request and kick-off call). "Notes Ln" = line n of `stakeholder-notes.masked.md` in this folder (workshop 1).

## 1. Executive summary

DemoTel receives about 18,000 complaints a month through the call centre, the mobile app, branches and social media, and tracks them in spreadsheets and email. It misses SLA deadlines, cannot tell the regulator how many complaints it closed on time, and customers repeat their story on every call. DemoTel wants one complaint-tracking capability across channels, with SLA alerts and a monthly regulator report. Phase 1 must go live before the next regulatory reporting cycle, in about four months.

## 2. Business context

### 2.1 Problem statement

Complaints are tracked in spreadsheets and email (Request). Agents search the CRM by mobile number and then check a shared Excel file (Notes L8), so each agent starts from scratch: one customer called five times about the same billing error (Notes L7). "Other" is 30% of all complaints, so the categories are not useful (Notes L9). The monthly regulator report takes two people three days to compile (Notes L10).

### 2.2 Business objectives

| ID | Objective | Measure of success | Target |
| --- | --- | --- | --- |
| BO-01 | Meet the regulator's SLA | Share of complaints acknowledged within 1 and resolved within 15 working days | [OPEN] Q-01 |
| BO-02 | Stop customers repeating their story | Repeat calls about the same complaint | [OPEN] Q-01 |
| BO-03 | Produce the regulator report without manual compilation | Effort per month (today 2 people × 3 days) | [OPEN] Q-01 |

### 2.3 Background and drivers

The telecom regulator requires acknowledgement within 1 working day and resolution within 15 working days, with escalation to the regulator possible after that (Request). [OPEN] Confirm the exact obligation with compliance.

## 3. Stakeholders and users

| Stakeholder / role | Interest | Involvement | Source of confirmation |
| --- | --- | --- | --- |
| Customer-care director | Fewer repeat calls; customers kept informed | Sponsor | Request; Notes L7, L13 |
| Call-centre supervisor | Full complaint history for agents; SLA alerts | User, consulted | Notes L8, L14 |
| Compliance officer | Regulator report; personal data not shown | Consulted | Notes L10, L11 |
| IT CRM lead | CRM and SMS gateway constraints | Consulted | Notes L12, L16 |
| BRD approver | Sign-off | Approver | [OPEN] Q-02 |

### 3.1 User groups

| User group | Description | Approx. number | Channel | Language (EN / AR) |
| --- | --- | --- | --- | --- |
| Call-centre agents | Log and handle complaints; use the CRM all day | [OPEN] Q-03 | Call centre (60% of complaints) | EN / AR |
| Supervisors | Monitor SLA, approve | [OPEN] Q-03 | Agent desktop | EN / AR |
| Customers | Complain through the app; receive SMS | 18,000 complaints a month | Mobile app (25%) | Mostly AR |
| Branch staff | Log walk-in complaints | [OPEN] Q-03 | Branch (10%) | EN / AR |
| Social-media team | Separate team | [OPEN] | Social media (5%) | [OPEN] |

## 4. Scope

### 4.1 In scope

- Logging complaints from the call centre, the mobile app and branches (Request).
- SLA dates, SLA alerts and the monthly regulator report (Request).
- SMS to the customer when a complaint is logged and resolved (Notes L13).

### 4.2 Out of scope

- [OPEN] Q-04 Social-media complaints: the customer-care director wants them in phase 1; IT says the social team's tool has no API. Not decided (Notes L15).
- [OPEN] Q-05 Refund handling (raised in workshop 1, Notes L17).

## 5. Current process (as-is)

A complaint arrives by phone, app, branch or social media. The agent searches the CRM by mobile number, checks the shared Excel file for earlier complaints, and records the complaint in a spreadsheet or email (Request; Notes L8). SLA dates are tracked by hand and deadlines are missed (Request). Each month, two people spend three days compiling the regulator report (Notes L10). Process map: [OPEN] `03-process-maps.md`.

## 6. Future process (to-be)

Every channel logs the complaint in one place. The agent sees the customer's earlier complaints on one screen when the call comes in (Notes L8). SLA dates are calculated on the Sunday–Thursday week, supervisors are alerted before a breach (Notes L14), the customer gets SMS updates (Notes L13), and the regulator report is produced from the data (Notes L10).

## 7. Business requirements

| ID | Requirement | Priority (MoSCoW) | Source | Rationale |
| --- | --- | --- | --- | --- |
| BR-001 | The business needs one record of each complaint across all channels. | Must | Request | Spreadsheets and email today |
| BR-002 | The business needs to meet the regulator's acknowledgement and resolution SLA. | Must | Request | Missed deadlines; regulator escalation |
| BR-003 | The business needs to report to the regulator monthly without manual compilation. | Must | Request; Notes L10 | 2 people × 3 days a month |
| BR-004 | The business needs customers not to repeat their story. | Must | Request; Notes L7 | Repeat calls |
| BR-005 | The business needs to keep customers informed about their complaint. | Should | Notes L13 | Customer-care director's request |
| BR-006 | The business needs to protect customers' personal data on screen and on calls. | Must | Notes L11, L17 | Audit finding |

## 8. Functional requirements

| ID | Requirement | Traces to | Priority | Acceptance criteria (summary) |
| --- | --- | --- | --- | --- |
| FR-001 | The system shall let an agent, a branch user or the mobile app log a complaint with channel, category and description. | BR-001 | Must | The complaint is stored with a unique reference and the channel it came from. |
| FR-002 | The system shall show the agent all of the customer's earlier complaints, with their status, on one screen when the call comes in. | BR-004 | Must | Given a customer with 3 earlier complaints, when the agent opens the customer, all 3 are listed with status and date, newest first. |
| FR-003 | The system shall categorise each complaint from a revised category list. | BR-003 | Must | Every complaint has exactly one category from the agreed list. [OPEN] Q-06 the list. |
| FR-004 | The system shall calculate the acknowledge-by and resolve-by dates for each complaint. | BR-002 | Must | A complaint received on Thursday 26 Nov 2026 is to be acknowledged by Sunday 29 Nov 2026 and resolved by Thursday 17 Dec 2026. |
| FR-005 | The system shall send the customer an SMS with the complaint reference when the complaint is logged. | BR-005 | Should | The SMS carries the reference and is in Arabic unless the customer's profile says English. |
| FR-006 | The system shall send the customer an SMS when the complaint is resolved. | BR-005 | Should | The SMS carries the reference and follows RULE-03. |
| FR-007 | The system shall alert the supervisor when a complaint is 2 working days from breaching its SLA. | BR-002 | Must | The supervisor is alerted in time. |
| FR-008 | The system shall produce the monthly regulator report: counts by category, channel and resolution time, and every complaint over 15 working days with its reason. | BR-003 | Must | The report for a month with 10 complaints over 15 working days lists all 10 with their reason, and its counts match the stored complaints. |
| FR-009 | The system shall show only the last four digits of the national ID on every screen. | BR-006 | Must | |
| FR-010 | The system shall require a reason when a complaint passes 15 working days unresolved. | BR-003 | Must | A complaint over 15 working days cannot be resolved without a reason. |

## 9. Non-functional requirements

| ID | Category | Requirement | Measure | Traces to |
| --- | --- | --- | --- | --- |
| NFR-001 | Performance | Handle complaint volume, including peaks after billing runs (1st and 15th) and network incidents | 18,000 complaints a month; peak rate [OPEN] Q-07 | BR-001 |
| NFR-002 | Availability | [OPEN] | [OPEN] | |
| NFR-003 | Security | National ID never shown in full (see FR-009) | Last four digits only | BR-006 |
| NFR-004 | Data residency and privacy | Data hosted in-country | In-country hosting | BR-006 |
| NFR-005 | Accessibility | [OPEN] | [OPEN] | |
| NFR-006 | Localisation | Arabic and English interfaces; the app is mostly used in Arabic | Both languages on every screen; RTL layout for Arabic | BR-001 |
| NFR-007 | Audit and logging | [OPEN] | [OPEN] | |

## 10. Business rules

| ID | Rule | Example | Source |
| --- | --- | --- | --- |
| RULE-01 | The working week is Sunday to Thursday. | Friday and Saturday are not working days. | Request |
| RULE-02 | Acknowledge within 1 working day; resolve within 15 working days. | Received Thursday → acknowledge by Sunday. | Request |
| RULE-03 | SMS is in Arabic by default, in English if the customer's profile says so. | | Notes L13 |
| RULE-04 | Refunds above 500 QAR need supervisor approval. | | Notes L17 |
| RULE-05 | A complaint with no customer response for 5 working days is closed automatically. | Last contact Sunday → closed the following Sunday. | Notes L14 |
| RULE-06 | Only the last four digits of the national ID are displayed. | | Notes L11 |

## 11. Data requirements

Complaint: reference, customer (CRM reference, never the mobile number or national ID as a key), channel, category, description, status, received date, SLA dates, reason if over 15 working days. Retention: [OPEN] Q-08.

## 12. Integrations and interfaces

| System | Direction | Purpose | Owner | Known constraints |
| --- | --- | --- | --- | --- |
| CRM | Read; [OPEN] write | Customer master; complaint reference | IT CRM lead | API limited to 50 requests per second (Notes L12); can it store a complaint reference? (Notes L16) |
| SMS gateway | Out | Customer SMS | IT | Shared with marketing (Notes L12) |
| Billing system | [OPEN] | [OPEN] | [OPEN] | |
| Mobile app (iOS, Android) | In | Customer complaints | [OPEN] | |

## 13. Reporting requirements

Monthly regulator report: see FR-008.

## 14. Assumptions

| ID | Assumption | Impact if wrong | Owner to confirm |
| --- | --- | --- | --- |
| A-01 | No public holidays in the working-week rule until a calendar is provided | SLA dates wrong on holidays | Compliance officer |

## 15. Constraints and dependencies

Go-live before the next regulatory reporting cycle, about four months (Request). Data hosted in-country (Request). CRM API rate limit (Notes L12).

## 16. Risks

| ID | Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| RSK-01 | The shared SMS gateway delays complaint SMS during marketing campaigns | [OPEN] | Medium | [OPEN] |
| RSK-02 | CRM rate limit at peak times (1st and 15th) | [OPEN] | High | [OPEN] |

## 17. Open questions

| ID | Question | Raised by | Owner | Due | Answer |
| --- | --- | --- | --- | --- | --- |
| Q-01 | What are the measurable targets for BO-01 to BO-03? | BA | Customer-care director | [OPEN] | |
| Q-02 | Who approves this BRD? | BA | Customer-care director | [OPEN] | |
| Q-03 | How many agents, supervisors and branch users? | BA | Call-centre supervisor | [OPEN] | |
| Q-04 | Are social-media complaints in phase 1? | Workshop 1 | Customer-care director with IT | [OPEN] | |
| Q-05 | Is refund handling in scope? | Workshop 1 | Customer-care director | [OPEN] | |
| Q-06 | What is the revised category list? | Workshop 1 | Call-centre supervisor | [OPEN] | |
| Q-07 | What is the peak complaint rate per hour? | BA | IT CRM lead | [OPEN] | |
| Q-08 | How long are complaints kept? | BA | Compliance officer | [OPEN] | |

## 18. Glossary

| Term | Meaning |
| --- | --- |
| Working day | Sunday to Thursday (RULE-01) |
| SLA | Acknowledge in 1 working day, resolve in 15 (RULE-02) |

## 19. Approval

| Name | Role | Decision | Date |
| --- | --- | --- | --- |
| [OPEN] | [OPEN] | | |
