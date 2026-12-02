# Process maps: DemoTel complaint escalation

> **Synthetic.** DemoTel is a fictional GCC mobile operator. Every name, number and figure is invented. Data class: 🟢 green.

| Field | Value |
| --- | --- |
| Client / business unit | DemoTel, Customer Care |
| Process | Complaint handling and escalation (logging to resolution or regulator escalation) |
| Version | 0.1 (draft) |
| Author (BA) | FPT BA |
| Date | 2026-12-01 |
| Status | Draft, not yet validated with someone who does the process today |
| Related deliverable | [01-brd.md](../scenarios/demotel-complaints/checkpoints/02-ba/01-brd.md) v0.2 |

**Sources.** "Card" = the BA's interview answers (Pair B answer card, `scenarios/demotel-complaints/checkpoints/02-ba/LAB.md`). "BRD" = `01-brd.md`. "Notes Ln" = line n of `stakeholder-notes.masked.md`. Anything not in these sources is marked `[OPEN]`. Estimates would be marked `[ESTIMATE]`; none were given, so there are none.

## 1. Interview record

The interview was run non-interactively. Each question was answered from the card only; where the card is silent, the BRD or notes are cited, or the point is `[OPEN]`.

| Round | Question | Answer | Source |
| --- | --- | --- | --- |
| 1 Boundaries | What starts the process? | A complaint is logged by any channel. | Card |
| 1 Boundaries | What ends it? | The complaint is resolved, or it is escalated to the regulator after 15 working days. | Card |
| 1 Boundaries | Which roles take part? | Agent, call-centre supervisor, compliance officer, customer. | Card |
| 1 Boundaries | Which systems today? | CRM, shared Excel file, email, SMS gateway. | Card |
| 1 Boundaries | Does auto-closure after 5 working days without customer response (RULE-05) end this process? | Not on the card. `[OPEN]` Q-11 | BRD RULE-05 |
| 2 Steps | Walk through today's steps. | Agent searches the CRM by mobile number, checks the shared Excel file, records the complaint in a spreadsheet or email. SLA dates are tracked by hand. Deadlines are missed. | Card |
| 2 Steps | Who acknowledges the complaint, how, and is the SMS gateway used today? | Not on the card. `[OPEN]` Q-09 | — |
| 2 Steps | Who investigates and resolves, in which system, and does anyone else get involved (billing, network, branch)? | Not on the card. `[OPEN]` Q-10 | — |
| 2 Steps | How long does each step take? | Not known, apart from the report (2 people × 3 days a month). `[OPEN]` Q-15 | Card |
| 3 Decisions | What happens to a late complaint today? | Exact steps not known. Supervisors find out about late complaints too late. `[OPEN]` Q-12 | Card |
| 3 Decisions | Who escalates to the regulator, how, and is it automatic at 15 working days or a decision? | Not on the card. BRD says escalation is "possible" after 15 working days. `[OPEN]` Q-13 | Card; BRD §2.3 |
| 3 Decisions | What happens when a complaint is rejected or information is missing? | Not on the card. `[OPEN]` Q-10 | — |
| 4 Pain points | Volumes? | About 18,000 complaints a month; peaks after billing runs (1st and 15th) and network incidents. Channel split 60% call centre, 25% app, 10% branch, 5% social media. | Card; BRD §3.1 |
| 4 Pain points | Where is the delay and rework? | Manual SLA tracking, missed deadlines, late discovery of late complaints, repeat calls (one customer called five times), report compiled by hand (2 people × 3 days a month). | Card; Notes L7, L10 |
| 4 Pain points | Wait times? | Not known. `[OPEN]` Q-15 | Card |
| 5 To-be | What changes? | One record for every channel. SLA dates on the Sunday–Thursday week. Supervisor alert 2 working days before breach. Reason recorded for complaints over 15 working days. Report from the data. SMS to the customer when logged and when resolved. | Card |
| 5 To-be | What stays manual, and why? | Not on the card. Investigation and resolution, supervisor action on alerts and regulator escalation are shown as manual with steps `[OPEN]`. Q-10, Q-12, Q-13 | — |

## 2. As-is process

### 2.1 Diagram

```mermaid
flowchart TB
    subgraph CUS["Customer"]
        C1(["Raises complaint: phone, app, branch or social media"])
    end

    subgraph AGT["Agent"]
        A1["Search customer by mobile number<br/>CRM"]
        A2["Check earlier complaints<br/>Shared Excel file"]
        A3["Record complaint<br/>Spreadsheet or email"]
        A4["Track SLA dates by hand<br/>Spreadsheet"]
        A5["Acknowledge, investigate, resolve<br/>Steps and system OPEN"]
        D1{"Resolved within<br/>15 working days?"}
    end

    subgraph SUP["Call-centre supervisor"]
        S1["Finds out about late complaint, too late"]
        S2["Escalation handling<br/>Steps OPEN"]
    end

    subgraph CMP["Compliance officer"]
        P1["Compile monthly regulator report by hand<br/>2 people x 3 days"]
    end

    E1(["Complaint resolved"])
    E2(["Escalated to regulator<br/>Who and how OPEN"])

    C1 --> A1 --> A2 --> A3 --> A4 --> A5 --> D1
    D1 -->|Yes| E1
    D1 -->|No| S1 --> S2
    S2 -->|Resolved late| E1
    S2 -->|Not resolved| E2
    E1 -.->|Monthly| P1
    E2 -.->|Monthly| P1
```

### 2.2 Step table

| Step | Role | System | Input | Output | Time | Pain point / change |
| --- | --- | --- | --- | --- | --- | --- |
| C1 Raise complaint | Customer | Phone, app, branch or social media | Customer's issue | Complaint received | `[OPEN]` | 18,000 a month; peaks on 1st, 15th and after network incidents (Card). Channels not joined up (BRD §2.1). |
| A1 Search customer | Agent | CRM | Mobile number | Customer record | `[OPEN]` | Mobile number used as search key (Notes L8). |
| A2 Check earlier complaints | Agent | Shared Excel file | Customer details | List of earlier complaints, if found | `[OPEN]` | Second system to check; agents start from scratch, customers repeat their story (Notes L7, L8). |
| A3 Record complaint | Agent | Spreadsheet or email | Complaint details | Complaint entry | `[OPEN]` | No single record; "Other" is 30% of categories (Notes L9). |
| A4 Track SLA dates | Agent `[ASSUMPTION]` A-02 | Spreadsheet `[ASSUMPTION]` A-02 | Received date | Due dates | `[OPEN]` | Tracked by hand; deadlines are missed (Card). |
| A5 Acknowledge, investigate, resolve | Agent `[ASSUMPTION]` A-03 | `[OPEN]` | Complaint entry | Resolution | `[OPEN]` | Steps unknown. Q-09, Q-10 |
| D1 Within 15 working days? | `[OPEN]` | Spreadsheet | Due dates | Path | — | No one is warned before the deadline (Card). |
| S1 Learns of late complaint | Call-centre supervisor | `[OPEN]` | `[OPEN]` | Awareness of breach | `[OPEN]` | Finds out too late (Card). |
| S2 Escalation handling | Call-centre supervisor | `[OPEN]` | Late complaint | Late resolution or regulator escalation | `[OPEN]` | Exact steps not known (Card). Q-12, Q-13 |
| P1 Compile regulator report | Compliance officer `[ASSUMPTION]` A-04 | Spreadsheets and email `[ASSUMPTION]` A-04 | All complaints for the month | Counts by category, channel, resolution time; complaints over 15 working days with reason | 2 people × 3 days a month | Manual compilation; reasons for late complaints not captured consistently `[ASSUMPTION]` A-05 (Notes L10). |

## 3. To-be process

The new complaint-tracking capability is shown as **Complaint system**. Its name and components are not decided; the HLD will assign `C-` IDs. Its automated steps have their own lane so they are visible.

### 3.1 Diagram

```mermaid
flowchart TB
    subgraph CUS["Customer"]
        C1(["Raises complaint: call centre, app or branch"])
        C2["Receives SMS with complaint reference"]
        C3["Receives resolution SMS"]
    end

    subgraph AGT["Agent"]
        A1["Open customer: all earlier complaints on one screen<br/>Complaint system, FR-002"]
        A2["Log complaint with channel and category<br/>Complaint system, FR-001, FR-003"]
        A3["Investigate and resolve<br/>Steps OPEN"]
        D2{"Over 15<br/>working days?"}
        A4["Record reason for delay<br/>Complaint system, FR-010"]
        D3{"Resolve late or<br/>escalate? Rule OPEN"}
    end

    subgraph SYS["Complaint system, automated"]
        Y1["Calculate acknowledge-by and resolve-by dates, Sun-Thu<br/>FR-004"]
        Y2["Send logged SMS<br/>SMS gateway, FR-005"]
        D1{"2 working days<br/>from breach?"}
        Y3["Alert supervisor<br/>FR-007"]
        Y4["Send resolved SMS<br/>SMS gateway, FR-006"]
        Y5["Produce monthly regulator report<br/>FR-008"]
    end

    subgraph SUP["Call-centre supervisor"]
        S1["Act on SLA alert<br/>Steps OPEN"]
    end

    subgraph CMP["Compliance officer"]
        P1["Review and submit report<br/>Steps OPEN"]
    end

    E1(["Complaint resolved"])
    E2(["Escalated to regulator<br/>Who and how OPEN"])

    C1 --> A1 --> A2 --> Y1
    Y1 --> Y2 --> C2
    Y1 --> D1
    D1 -->|Yes| Y3 --> S1 --> A3
    D1 -->|No| A3
    A3 --> D2
    D2 -->|No| Y4
    D2 -->|Yes| A4 --> D3
    D3 -->|Resolve| Y4
    D3 -->|Escalate| E2
    Y4 --> C3 --> E1
    E1 -.->|Monthly| Y5
    E2 -.->|Monthly| Y5
    Y5 --> P1
```

Social-media complaints are not shown: whether they are in phase 1 is undecided (BRD Q-04).

### 3.2 Step table

| Step | Role | System | Input | Output | Time | Pain point / change |
| --- | --- | --- | --- | --- | --- | --- |
| C1 Raise complaint | Customer | Call centre, app, branch | Customer's issue | Complaint received | `[OPEN]` | Same channels; social media `[OPEN]` Q-04. App complaints arrive directly (FR-001). |
| A1 Open customer history | Agent | Complaint system | Customer identified via CRM `[OPEN]` Q-14 | All earlier complaints with status, newest first | `[OPEN]` | **Changed:** replaces A1 + A2; no shared Excel file (FR-002, BR-004). |
| A2 Log complaint | Agent (branch user or app for other channels, FR-001) | Complaint system | Complaint details | One record with reference, channel, category | `[OPEN]` | **Changed:** one record for every channel (Card, BR-001); revised category list `[OPEN]` Q-06. |
| Y1 Calculate SLA dates | Complaint system | Complaint system | Received date | Acknowledge-by and resolve-by dates on Sun–Thu week | Automated | **Automated:** replaces A4 (FR-004, RULE-01, RULE-02). Public holidays not covered (BRD A-01). |
| Y2 Send logged SMS | Complaint system | SMS gateway | Reference, customer language | SMS in Arabic, or English per profile | Automated | **New:** (FR-005, RULE-03). Shared gateway risk (BRD RSK-01). |
| D1 Near breach? | Complaint system | Complaint system | SLA dates, status | Alert or no alert | Automated | **New control:** 2 working days before breach (Card, FR-007). |
| Y3 Alert supervisor | Complaint system | Complaint system | Near-breach complaint | Alert | Automated | **New:** replaces "finds out too late" (Card). Alert channel `[OPEN]` (BRD FR-007 criterion is vague). |
| S1 Act on alert | Call-centre supervisor | Complaint system `[ASSUMPTION]` A-06 | Alert | `[OPEN]` | `[OPEN]` | Steps not known. Q-12 |
| A3 Investigate and resolve | Agent `[ASSUMPTION]` A-03 | `[OPEN]` | Complaint record | Resolution | `[OPEN]` | Unchanged as far as known; steps `[OPEN]` Q-10. |
| D2 Over 15 working days? | Complaint system | Complaint system | Resolve-by date | Path | Automated | Check enforced by the system (FR-010). |
| A4 Record reason | Agent `[ASSUMPTION]` A-03 | Complaint system | Late complaint | Reason stored | `[OPEN]` | **New control:** cannot resolve without a reason (Card, FR-010); feeds the report (FR-008). |
| D3 Resolve late or escalate? | `[OPEN]` | `[OPEN]` | Late complaint, reason | Path | `[OPEN]` | Rule and decision-maker `[OPEN]` Q-13. |
| Y4 Send resolved SMS | Complaint system | SMS gateway | Resolved complaint | SMS per RULE-03 | Automated | **New:** (Card, FR-006). |
| Y5 Produce regulator report | Complaint system | Complaint system | All complaints for the month | Counts by category, channel, resolution time; complaints over 15 working days with reason | Automated | **Automated:** replaces 2 people × 3 days (Card, FR-008). |
| P1 Review and submit report | Compliance officer `[ASSUMPTION]` A-04 | `[OPEN]` | Generated report | Submitted report | `[OPEN]` | Review and submission steps `[OPEN]` Q-16. |

## 4. Analysis

### 4.1 Changes from as-is to to-be

| Type | Change | Source |
| --- | --- | --- |
| Step removed | Checking the shared Excel file for earlier complaints (as-is A2) | Card; FR-002 |
| Step removed | Recording the complaint in a spreadsheet or email (as-is A3), replaced by one record | Card; FR-001 |
| Step removed | Manual compilation of the regulator report (as-is P1), replaced by generation plus review | Card; FR-008 |
| Hand-off removed | Agent to spreadsheet to compliance for reporting data: report reads the complaint records directly | Card; FR-008 |
| Hand-off removed | Supervisor no longer relies on someone noticing a late complaint: system alerts directly | Card; FR-007 |
| Manual step automated | SLA date calculation on the Sun–Thu week (as-is A4) | Card; FR-004 |
| Manual step automated | Regulator report | Card; FR-008 |
| Manual step automated | Customer SMS on logging and resolution | Card; FR-005, FR-006 |
| New control | Near-breach alert 2 working days before the SLA | Card; FR-007 |
| New control | Reason required before a complaint over 15 working days can be resolved | Card; FR-010 |
| New control | Category from a revised list, not free "Other" | Notes L9; FR-003 |
| Unchanged / unknown | Investigation and resolution, supervisor action on alerts, regulator escalation | `[OPEN]` Q-10, Q-12, Q-13 |

### 4.2 Implied requirements

Existing FRs that this map confirms: FR-001, FR-002, FR-003, FR-004, FR-005, FR-006, FR-007, FR-008, FR-010.

Candidate new requirements, for the BA to confirm before adding to the BRD. IDs continue the BRD numbering but are **candidates only**.

| Candidate ID | Candidate requirement | Traces to | Why the map implies it | Status |
| --- | --- | --- | --- | --- |
| FR-011 (candidate) | The system shall record when and how a complaint was acknowledged. | BR-002 | FR-004 calculates an acknowledge-by date, but no FR records that acknowledgement happened, so the 1-working-day SLA cannot be reported or alerted on. | `[OPEN]` Q-09 |
| FR-012 (candidate) | The system shall record that a complaint was escalated to the regulator, with date and reason. | BR-002, BR-003 | Escalation is an end state of the process (Card), but no FR captures it. | `[OPEN]` Q-13 |
| FR-013 (candidate) | The system shall let the supervisor record the action taken on an SLA alert. | BR-002 | The alert (FR-007) has no defined follow-up. | `[OPEN]` Q-12 |
| FR-014 (candidate) | Earlier complaints held in the shared Excel file shall be available in the customer's history. | BR-004 | FR-002 shows "all earlier complaints"; at go-live those exist only in Excel. | `[OPEN]` Q-17 |

## 5. Assumptions

| ID | Assumption | Impact if wrong | Owner to confirm |
| --- | --- | --- | --- |
| A-02 | Today the agent tracks SLA dates, in a spreadsheet. The card says "tracked by hand" without saying who or where. | As-is lane and pain point wrong | Call-centre supervisor |
| A-03 | The agent who logs the complaint also investigates, resolves and records the delay reason. | Missing lanes (for example back-office or billing team) and hand-offs | Call-centre supervisor |
| A-04 | The compliance officer's team compiles (as-is) and reviews (to-be) the regulator report. | Wrong lane for reporting | Compliance officer |
| A-05 | Reasons for late complaints are not captured consistently today. | Overstates the benefit of FR-010 | Compliance officer |
| A-06 | The supervisor acts on alerts inside the complaint system. | Alert channel and UX wrong | Call-centre supervisor |

## 6. Open questions

| ID | Question | Raised by | Owner | Due | Answer |
| --- | --- | --- | --- | --- | --- |
| Q-09 | Who acknowledges a complaint, how (SMS, call, other), and is the SMS gateway used for complaints today? | BA | Call-centre supervisor | `[OPEN]` | |
| Q-10 | What are the investigation and resolution steps, who is involved (billing, network, branch, back office), and what happens when information is missing or the complaint is rejected? | BA | Call-centre supervisor | `[OPEN]` | |
| Q-11 | Is auto-closure after 5 working days with no customer response (RULE-05) an end of this process, and does it count as "resolved" for the SLA and the report? | BA | Compliance officer | `[OPEN]` | |
| Q-12 | What does the supervisor do today about a late complaint, and what should they do on receiving an alert? | BA | Call-centre supervisor | `[OPEN]` | |
| Q-13 | Who escalates a complaint to the regulator, how, and is escalation automatic at 15 working days or a decision? | BA | Compliance officer | `[OPEN]` | |
| Q-14 | How is the customer identified in the to-be process: CRM lookup by mobile number, then CRM reference as key (BRD §11)? Can the CRM store the complaint reference (Notes L16)? | BA | IT CRM lead | `[OPEN]` | |
| Q-15 | How long does each step take today, and how long do complaints wait between steps? | BA | Call-centre supervisor | `[OPEN]` | |
| Q-16 | How is the regulator report reviewed, approved and submitted? | BA | Compliance officer | `[OPEN]` | |
| Q-17 | Must earlier complaints in the shared Excel file be migrated into the new system? | BA | Customer-care director | `[OPEN]` | |

Also still open from the BRD and relevant here: Q-04 (social media in phase 1), Q-05 (refunds; RULE-04 supervisor approval above 500 QAR would add a step to the to-be map if in scope), Q-06 (category list), Q-07 (peak rate).

## 7. Review checklist

| Check | Status |
| --- | --- |
| Swimlanes use roles, not personal names | Done |
| Every step traces to the card, a BRD ID or a notes line | Done |
| No times or volumes invented; unknowns are `[OPEN]` | Done |
| Each diagram under about 20 nodes | As-is 12 nodes, to-be 19. Consider splitting escalation into a sub-process once Q-12 and Q-13 are answered |
| Diagrams render (GitHub, VS Code Markdown preview or mermaid.live) | To check |
| Validated with someone who does the process today | To do |
