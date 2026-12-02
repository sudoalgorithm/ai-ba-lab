# User Stories: DemoTel complaint tracking

> **Synthetic.** DemoTel is a fictional GCC mobile operator. Every name, number, reference and date in the examples is invented. Data class: 🟢 green.

| Field | Value |
| --- | --- |
| Source BRD | `01-brd.md` version 0.2 (draft, in review) |
| Release / sprint scope | FR-002, FR-007, FR-009 only |
| Story size limit | Each story fits in one two-week sprint |
| Backlog tool | Azure DevOps (import file: `02-user-stories.csv`) |
| Author | FPT BA (drafted with AI assistance) |
| Date | 2026-12-01 |

**Read this first: two release dependencies.** Two of the three in-scope FRs depend on FRs that are **not** in this release:

- **FR-002** (complaint history) needs stored complaints. Complaints are logged by **FR-001**, which is out of this release. Where the history comes from is `[OPEN]` Q-09 (DEP-01).
- **FR-007** (SLA alert) needs a resolve-by date on each complaint. That date is calculated by **FR-004**, which is out of this release. `[OPEN]` Q-10 (DEP-02).

Resolve Q-09 and Q-10 before sprint planning. Until then, US-001 and US-002 cannot be shown working with real data.

**Screens.** There is no `04-ux-spec.md` yet, so no `SCR-` IDs exist. Screens are named in words and marked `[OPEN]`. Add the `SCR-` IDs when `ux-screen-spec` has run.

**Examples.** Customers and complaints in the scenarios use test references (`CUST-TEST-…`, `CMP-TEST-…`). No real identifiers are used. National IDs are described only by their last four digits.

## Stories

### US-001: See the customer's earlier complaints on one screen

**As a** call-centre agent, **I want** to see all of the customer's earlier complaints, with their status, on one screen when I open the customer, **so that** the customer does not have to repeat their story (BR-004).

| Field | Value |
| --- | --- |
| Traces to | FR-002, BR-004 (also BR-001: one record across channels) |
| Screens | Customer view on the agent desktop `[OPEN]` SCR- ID |
| Priority | Must |
| Estimate | [Points, after refinement] |
| Business rules | RULE-06 (national ID shown on this screen is masked; see US-003) |
| Relevant NFRs | NFR-001 (volume and peaks), NFR-003, NFR-006 (Arabic and English, RTL) |
| Dependencies | DEP-01 complaint data (Q-09); CRM read access (BRD §12), rate limit 50 requests per second (RSK-02) |

**Acceptance criteria**

```gherkin
Feature: Customer complaint history on the agent desktop

  Scenario: Main path - agent sees every earlier complaint, newest first
    Given customer CUST-TEST-001 has 3 earlier complaints:
      | Reference     | Channel     | Status   | Received   |
      | CMP-TEST-0001 | Call centre | Closed   | 2026-08-03 |
      | CMP-TEST-0002 | Branch      | Resolved | 2026-10-12 |
      | CMP-TEST-0003 | Mobile app  | Open     | 2026-11-24 |
    When the agent opens customer CUST-TEST-001
    Then all 3 complaints are listed on one screen
    And each complaint shows its status and received date
    And the complaints are in this order: CMP-TEST-0003, CMP-TEST-0002, CMP-TEST-0001

  Scenario: Alternative path - complaints from every channel appear together
    Given customer CUST-TEST-002 has one complaint logged through the mobile app
    And one complaint logged at a branch
    When the agent opens customer CUST-TEST-002
    Then both complaints are listed on the same screen
    And the agent does not need to open any other system or file to see them

  Scenario: Alternative path - customer has no earlier complaints
    Given customer CUST-TEST-003 has no earlier complaints
    When the agent opens customer CUST-TEST-003
    Then the screen states that the customer has no earlier complaints

  Scenario: Alternative path - Arabic interface
    Given the agent's interface language is Arabic
    And customer CUST-TEST-001 has 3 earlier complaints
    When the agent opens customer CUST-TEST-001
    Then the list is laid out right to left
    And the complaint references and dates are displayed without their characters being reordered

  Scenario: Failure - history cannot be loaded
    Given the complaint history for customer CUST-TEST-001 cannot be retrieved
    When the agent opens customer CUST-TEST-001
    Then the agent is told that the history could not be loaded
    And the screen does not state that the customer has no earlier complaints
```

**Notes and open questions**

- `[OPEN]` Q-09 (DEP-01): FR-001 (logging) is not in this release. Will the history come from migrated spreadsheet data, from a phased go-live of FR-001, or from somewhere else? Without an answer this story has no data to show.
- `[OPEN]` Q-11: FR-002 says "when the call comes in", but its acceptance criterion says "when the agent opens the customer". Does the customer view need to open automatically from the telephony system (a screen pop)? No telephony integration is listed in BRD §12. This story covers only opening the customer by hand. A screen pop would be a separate story.
- `[OPEN]` Q-18: What is the agreed list of complaint statuses? "Open", "Resolved" and "Closed" above are examples only.
- `[OPEN]` Q-19: Should the list show every earlier complaint regardless of age, or only those within the retention period (Q-08)? Is there a limit per screen?
- `[ASSUMPTION]` A-04: When the history cannot be loaded, the agent is told so rather than shown an empty list, so that the agent does not wrongly tell the customer there is no history. Confirm with the call-centre supervisor.
- The customer is identified by the CRM reference, not the mobile number or national ID (BRD §11).
- Arabic layout: references and dates are mixed-direction text inside an RTL layout. Flag for UX: isolate them so they are not reversed.

---

### US-002: Alert the supervisor two working days before a complaint breaches its resolution SLA

**As a** supervisor, **I want** to be alerted when an unresolved complaint is 2 working days from its resolve-by date, **so that** my team can resolve it before it breaches the regulator's SLA (BR-002).

| Field | Value |
| --- | --- |
| Traces to | FR-007, BR-002 |
| Screens | `[OPEN]` depends on the alert channel (Q-13) |
| Priority | Must |
| Estimate | [Points, after refinement] |
| Business rules | RULE-01 (Sunday to Thursday working week), RULE-02 (resolve within 15 working days), RULE-05 (automatic closure) |
| Relevant NFRs | NFR-006 (alert text in Arabic and English) |
| Dependencies | DEP-02 resolve-by date from FR-004 (Q-10); A-01 (no public holidays yet) |

**Acceptance criteria**

```gherkin
Feature: SLA breach alert for supervisors

  Scenario: Main path - supervisor is alerted 2 working days before the resolve-by date
    Given complaint CMP-TEST-0101 was received on Thursday 26 November 2026
    And its resolve-by date is Thursday 17 December 2026
    And it is not resolved
    When the working day Tuesday 15 December 2026 starts
    Then the supervisor is alerted about CMP-TEST-0101
    And the alert shows the complaint reference and the resolve-by date

  Scenario: Alternative path - the weekend is not counted
    Given complaint CMP-TEST-0102 was received on Sunday 29 November 2026
    And its resolve-by date is Sunday 20 December 2026
    And it is not resolved
    When the working day Wednesday 16 December 2026 starts
    Then the supervisor is alerted about CMP-TEST-0102
    And no alert was raised for CMP-TEST-0102 on Friday 18 or Saturday 19 December 2026

  Scenario: Alternative path - complaint resolved before the alert is due
    Given complaint CMP-TEST-0103 has a resolve-by date of Thursday 17 December 2026
    And it was resolved on Monday 14 December 2026
    When the working day Tuesday 15 December 2026 starts
    Then no alert is raised for CMP-TEST-0103

  Scenario: Alternative path - complaint closed automatically before the alert is due
    Given complaint CMP-TEST-0104 has a resolve-by date of Thursday 17 December 2026
    And it was closed automatically under RULE-05 on Sunday 13 December 2026
    When the working day Tuesday 15 December 2026 starts
    Then no alert is raised for CMP-TEST-0104

  Scenario: Failure - complaint has no resolve-by date
    Given unresolved complaint CMP-TEST-0105 has no resolve-by date
    When the daily alert check runs
    Then CMP-TEST-0105 is not silently skipped
    And the supervisor is told that CMP-TEST-0105 has no resolve-by date
```

**Notes and open questions**

- `[OPEN]` Q-10 (DEP-02): FR-004 (SLA date calculation) is not in this release. Where does the resolve-by date come from?
- `[OPEN]` Q-12: Does FR-007 apply to the acknowledgement SLA as well? The acknowledgement deadline is 1 working day, so "2 working days before breach" cannot apply to it as written. This story covers the resolution SLA only.
- `[OPEN]` Q-13: How is the supervisor alerted: on the agent desktop, by email, by SMS, or another way? The SMS gateway is shared with marketing (RSK-01).
- `[OPEN]` Q-14: Which supervisor gets the alert: the supervisor of the assigned agent's team, all supervisors, or a rota? How are complaints assigned to teams?
- `[ASSUMPTION]` A-02: "2 working days from breaching" means the alert is raised at the start of the working day when 2 working days remain up to and including the resolve-by date. Examples: resolve-by Thursday 17 Dec 2026 → alert Tuesday 15 Dec; resolve-by Sunday 20 Dec 2026 → alert Wednesday 16 Dec. The 15-working-day counts in the examples follow the FR-004 example (the day of receipt is not counted). Confirm the exact time of day with the call-centre supervisor.
- `[ASSUMPTION]` A-05: A complaint with no resolve-by date is reported to the supervisor rather than ignored. This is not in the BRD. Confirm, or remove the failure scenario once Q-10 is answered.
- A-01 applies: public holidays are not excluded until a calendar is provided, so alerts may fall on a holiday.
- Not in the BRD and not included: repeating the alert, escalating if the supervisor does not act, and alerting on the breach day itself.

---

### US-003: Show only the last four digits of the national ID on staff screens

**As a** compliance officer, **I want** every staff screen to show only the last four digits of a customer's national ID, **so that** customers' personal data is protected on screen and the audit finding is not repeated (BR-006).

| Field | Value |
| --- | --- |
| Traces to | FR-009, BR-006 |
| Screens | Every agent, supervisor and branch screen that shows a national ID `[OPEN]` SCR- IDs |
| Priority | Must |
| Estimate | [Points, after refinement] |
| Business rules | RULE-06 |
| Relevant NFRs | NFR-003 (national ID never shown in full), NFR-004, NFR-006 (RTL) |
| Dependencies | Inventory of screens that show the national ID (from the UX specification) |

**Acceptance criteria**

```gherkin
Feature: National ID masking on staff screens

  Scenario: Main path - customer view shows only the last four digits
    Given customer CUST-TEST-001 has a national ID ending in 4821
    When an agent opens customer CUST-TEST-001
    Then the national ID field shows the digits 4821
    And no other digit of the national ID is visible

  Scenario Outline: Alternative path - masking applies on every staff screen
    Given customer CUST-TEST-001 has a national ID ending in 4821
    When a <user> opens the <screen> for customer CUST-TEST-001
    Then only the digits 4821 of the national ID are visible

    Examples:
      | user                  | screen                |
      | call-centre agent     | customer view         |
      | call-centre agent     | complaint detail      |
      | supervisor            | SLA alert (US-002)    |
      | branch user           | customer view         |

  Scenario: Alternative path - Arabic interface
    Given the user's interface language is Arabic
    And customer CUST-TEST-001 has a national ID ending in 4821
    When the user opens customer CUST-TEST-001
    Then the national ID field shows the digits 4821 in that order
    And no other digit of the national ID is visible

  Scenario: Validation - the full national ID is not sent to the screen
    Given customer CUST-TEST-001 has a national ID ending in 4821
    When an agent opens customer CUST-TEST-001
    Then the data sent to the agent's browser contains only the last four digits of the national ID
    And the full national ID cannot be revealed by copying, printing, or inspecting the page
```

**Notes and open questions**

- `[OPEN]` Q-15: How are the hidden digits shown (for example a fixed mask such as `•••• 4821`, or a mask of the ID's real length)? In Arabic, are digits shown as Western (0–9) or Arabic-Indic (٠–٩) numerals? RTL implication: in an Arabic layout the mask and the four digits must not swap sides or reverse order. Flag for UX (`ux-bilingual-content`).
- `[OPEN]` Q-17: FR-009 says "every screen". Does the same rule apply to exports, printed letters, and the regulator report (FR-008, not in this release)? Does it apply to search: can staff search by full national ID?
- `[ASSUMPTION]` A-03: Masking happens before the data leaves the server, so the full ID is not in the page or the browser's network traffic. This is how the validation scenario reads "never shown in full" (NFR-003). Confirm with the solution architect and the compliance officer.
- Application logs are not screens and are not covered here. Logging rules are still `[OPEN]` in NFR-007.

---

### US-004: Show only the last four digits of the national ID in the mobile app

**As a** customer using the mobile app, **I want** the app to show only the last four digits of my national ID, **so that** my personal data is protected if someone else sees my screen (BR-006).

| Field | Value |
| --- | --- |
| Traces to | FR-009, BR-006 |
| Screens | Mobile app (iOS, Android) screens that show a national ID `[OPEN]` SCR- IDs |
| Priority | Must |
| Estimate | [Points, after refinement] |
| Business rules | RULE-06 |
| Relevant NFRs | NFR-003, NFR-006 (the app is mostly used in Arabic; RTL) |
| Dependencies | Q-16 (does the app show the national ID at all?); mobile app owner `[OPEN]` (BRD §12) |

**Acceptance criteria**

```gherkin
Feature: National ID masking in the mobile app

  Scenario: Main path - app shows only the last four digits
    Given customer CUST-TEST-004 has a national ID ending in 7310
    And the customer is signed in to the mobile app
    When the customer opens a screen that shows their national ID
    Then only the digits 7310 are visible

  Scenario: Alternative path - Arabic interface
    Given the app language is Arabic
    And customer CUST-TEST-004 has a national ID ending in 7310
    When the customer opens a screen that shows their national ID
    Then the digits 7310 are shown in that order in the right-to-left layout
    And no other digit of the national ID is visible

  Scenario: Validation - the full national ID is not sent to the app
    Given customer CUST-TEST-004 has a national ID ending in 7310
    When the app requests the customer's details
    Then the response contains only the last four digits of the national ID
```

**Notes and open questions**

- `[OPEN]` Q-16: Does the mobile app show the customer's national ID on any screen? If not, this story reduces to the validation scenario (the app's data responses never carry the full ID) and may be merged into US-003.
- Split from US-003 because the mobile app is a different surface, probably built by a different team, and can be delivered and tested on its own.
- `[ASSUMPTION]` A-03 applies (masking before the data leaves the server).
- Q-15 applies (mask format and numerals).

---

## Coverage

| Requirement | Stories | Status |
| --- | --- | --- |
| FR-002 | US-001 | Covered. Blocked on data source (Q-09). Screen pop on incoming call not covered (Q-11). |
| FR-007 | US-002 | Covered for the resolution SLA. Blocked on resolve-by dates (Q-10). Acknowledgement SLA `[OPEN]` (Q-12). |
| FR-009 | US-003, US-004 | Covered for screens. Exports, print and search `[OPEN]` (Q-17). |

Out of this release (no stories, by decision): FR-001, FR-003, FR-004, FR-005, FR-006, FR-008, FR-010.

## Gaps

- FRs in scope without stories: none.
- Stories without an FR: none.
- FR-009 has no acceptance criterion in the BRD (§8). The scenarios in US-003 and US-004 are drafted from RULE-06 and NFR-003. Ask the compliance officer to confirm them, and add the summary criterion to the BRD.
- FR-007's acceptance criterion in the BRD ("alerted in time") cannot be tested as written. US-002 makes it testable using A-02. Update the BRD once A-02 is confirmed.

## Dependencies, assumptions and open questions (for the RAID log)

New IDs continue from the BRD (A-01, Q-01 to Q-08).

| ID | Type | Item | Story | Owner to confirm |
| --- | --- | --- | --- | --- |
| DEP-01 | Dependency | FR-002 needs stored complaints; FR-001 is out of this release | US-001 | Customer-care director |
| DEP-02 | Dependency | FR-007 needs resolve-by dates; FR-004 is out of this release | US-002 | Customer-care director |
| A-02 | Assumption | Alert at the start of the working day when 2 working days remain to the resolve-by date | US-002 | Call-centre supervisor |
| A-03 | Assumption | National ID is masked on the server, not only on screen | US-003, US-004 | Solution architect, compliance officer |
| A-04 | Assumption | If the history cannot be loaded, the agent is told so rather than shown an empty list | US-001 | Call-centre supervisor |
| A-05 | Assumption | A complaint with no resolve-by date is reported to the supervisor | US-002 | Call-centre supervisor |
| Q-09 | Question | Where will the complaint history come from in this release? | US-001 | Customer-care director, IT CRM lead |
| Q-10 | Question | Where will the resolve-by date come from in this release? | US-002 | Customer-care director |
| Q-11 | Question | Must the customer view open automatically when the call comes in (telephony integration)? | US-001 | Call-centre supervisor, IT |
| Q-12 | Question | Does the 2-day alert apply to the acknowledgement SLA? | US-002 | Call-centre supervisor, compliance officer |
| Q-13 | Question | How is the supervisor alerted (desktop, email, SMS)? | US-002 | Call-centre supervisor |
| Q-14 | Question | Which supervisor receives each alert? | US-002 | Call-centre supervisor |
| Q-15 | Question | Mask format, and Western or Arabic-Indic numerals in Arabic | US-003, US-004 | Compliance officer, UX |
| Q-16 | Question | Does the mobile app show the national ID at all? | US-004 | Mobile app owner `[OPEN]` |
| Q-17 | Question | Does the masking rule cover exports, print, reports and search? | US-003 | Compliance officer |
| Q-18 | Question | What is the agreed list of complaint statuses? | US-001 | Call-centre supervisor |
| Q-19 | Question | Is there an age or count limit on the history shown? | US-001 | Call-centre supervisor, compliance officer |

## Review checklist

- [ ] Every story traces to an in-scope FR and a BR.
- [ ] Every story has a main path, an alternative path, and a failure or validation scenario.
- [ ] No behaviour is added beyond the BRD, except items marked `[ASSUMPTION]`.
- [ ] Dependencies DEP-01 and DEP-02 are discussed with the customer-care director before sprint planning.
- [ ] Arabic and RTL implications are flagged (US-001, US-003, US-004).
- [ ] Each story is small enough for one two-week sprint (confirm at refinement).
- [ ] New A-, Q- and DEP- items are added to the RAID log (`pm-raid-log`).
