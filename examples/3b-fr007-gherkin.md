# Demo 3b: FR-007 rewritten as Gherkin

> Real run of prompt 3b (`prompts.md`) with Claude Code, headless, on 2026-12-01 at 12:09. Synthetic data. Dates checked by hand against the Sunday–Thursday calendar.

The current criterion, "The supervisor is alerted in time", gives no date or condition to check, so nothing can pass or fail it. Below is a Gherkin replacement. It uses only RULE-01 (Sunday–Thursday week), RULE-02 (resolve within 15 working days), A-01 (no public holidays) and the dates from FR-004's example. I checked all the dates against the 2026 calendar. Nothing is saved yet.

```gherkin
Feature: FR-007 Alert the supervisor 2 working days before a complaint breaches its resolution SLA
  Traces to BR-002. Working days are Sunday to Thursday (RULE-01).
  A complaint must be resolved within 15 working days (RULE-02).
  No public holidays are applied until a calendar is provided (A-01).
  [ASSUMPTION] "2 working days from breaching" means the resolve-by date minus 2 working days.
  [OPEN] Q-12 Whether FR-007 also covers the 1-working-day acknowledgement SLA.

  Background:
    Given the working week is Sunday to Thursday
    And no public holidays are configured

  Scenario: Supervisor is alerted 2 working days before the resolve-by date
    Given a complaint was received on Thursday 26 Nov 2026
    And its resolve-by date is Thursday 17 Dec 2026
    And the complaint is not resolved
    When the date reaches Tuesday 15 Dec 2026 at [OPEN] Q-11 time of day
    Then the [OPEN] Q-09 responsible supervisor receives an SLA alert for the complaint through [OPEN] Q-10 channel
    And the supervisor received no SLA alert for the complaint before Tuesday 15 Dec 2026

  Scenario: Alert date falls before the Friday-Saturday weekend
    # Counting calendar days instead of working days would give Saturday 12 Dec, which is wrong.
    Given a complaint was received on Monday 23 Nov 2026
    And its resolve-by date is Monday 14 Dec 2026
    And the complaint is not resolved
    When the date reaches Thursday 10 Dec 2026 at [OPEN] Q-11 time of day
    Then the responsible supervisor receives an SLA alert for the complaint
    And the supervisor received no SLA alert for the complaint before Thursday 10 Dec 2026

  Scenario: No alert for a complaint resolved before the alert date
    Given a complaint was received on Thursday 26 Nov 2026
    And its resolve-by date is Thursday 17 Dec 2026
    And the complaint was resolved on Monday 14 Dec 2026
    When the date reaches Tuesday 15 Dec 2026
    Then no SLA alert is sent to any supervisor for the complaint
```

**How the dates were worked out**
- **Main path:** the FR-004 example gives a resolve-by date of Thursday 17 Dec. One working day before that is Wednesday 16 Dec, so the alert date is Tuesday 15 Dec.
- **Weekend case:** a complaint received Monday 23 Nov is due Monday 14 Dec (15 working days). Counting back skips the weekend: Sunday 13 Dec is one working day before, Thursday 10 Dec is two. Saturday 12 Dec, the calendar-day answer, is wrong.

**One interpretation I made, needs confirming**
- I read "2 working days from breaching" as the resolve-by date minus 2 working days. It could also mean "when 2 working days are left, counting today". That reading would move the alert date by a day.

**New open questions** (Q-09 to Q-13 are the next free IDs in section 17)

| ID | Question | Suggested owner |
| --- | --- | --- |
| Q-09 | Which supervisor gets the alert: the agent's team supervisor, the supervisor of the channel, or all supervisors? | Call-centre supervisor |
| Q-10 | How is the alert delivered (agent desktop, email, other), and what must it show? | Call-centre supervisor |
| Q-11 | At what time of day does the alert fire, and at what time on the resolve-by date does a complaint count as breached? | Call-centre supervisor / Compliance officer |
| Q-12 | Does FR-007 also apply to the acknowledgement SLA? With only 1 working day to acknowledge, a 2-day warning isn't possible. | Compliance officer |
| Q-13 | Is the alert repeated or escalated if the complaint is still unresolved after the first alert, or after it breaches? | Call-centre supervisor |

A shorter version for the summary column in the FR table: *"Given an unresolved complaint due Monday 14 Dec 2026, the supervisor is alerted on Thursday 10 Dec 2026 (2 working days before, skipping Friday and Saturday), and not before. See Gherkin."*

Tell me if you want this saved to the BRD with the new open questions added to section 17.
