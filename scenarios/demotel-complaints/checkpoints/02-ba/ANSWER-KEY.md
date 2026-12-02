# Answer key: checkpoint 02-ba (presenter and lab facilitator only)

`01-brd.md` in this folder is "a colleague's BRD from last week". Three weaknesses are planted in it on purpose:

| # | Where | Planted weakness | How a BA catches it | Caught by |
| --- | --- | --- | --- | --- |
| 1 | §10 RULE-05 | **Invented rule:** "A complaint with no customer response for 5 working days is closed automatically." Its source, Notes L14, actually says supervisors want an alert 2 working days before an SLA breach. | Check the source column: open the cited line. | Demo 3a (source check). Checked 1 Dec: found first. |
| 2 | §8 FR-007 | **Vague criterion:** "The supervisor is alerted in time." | Ask: what would a tester type in? Which dates? | Demo 3b (rewrite as Gherkin) |
| 3 | §8 FR-009 | **No acceptance criterion at all** (empty cell). | The coverage check in `ba-brd-to-stories`, or any reviewer reading §8. | Lab task A |

## Real findings the AI also made (not planted)

From the real run in [expected/3a-source-check.md](../../../../examples/3a-source-check.md). These are good to discuss, because they're judgement calls:

- **RULE-04 (refunds over 500 QAR):** the quote is real, but refunds are undecided scope (Q-05). Should it be a rule yet?
- **FR-010:** "cannot be resolved without a reason" goes further than the notes, which only say the report needs the reason.
- **FR-003:** nobody actually asked for a new category list; the notes state the problem ("Other" is 30%).
- **FR-009 / RULE-06:** the request also mentions residence permits; the BRD only covers the national ID.

## Model answer for FR-007 (for comparison)

```gherkin
Scenario: Alert when 2 working days are left
  Given a complaint received on Thursday 26 Nov 2026, so resolve-by is Thursday 17 Dec 2026
  When the date reaches Tuesday 15 Dec 2026, with 2 working days left (Wed 16, Thu 17)
  Then the supervisor is alerted about that complaint

Scenario: The weekend is not counted
  Given a complaint received on Sunday 29 Nov 2026, so resolve-by is Sunday 20 Dec 2026
  When the date reaches Wednesday 16 Dec 2026, with 2 working days left (Thu 17, Sun 20)
  Then the supervisor is alerted
  And the alert is not left until Friday 18 Dec, which is 2 calendar days before

Scenario: No alert for a resolved complaint
  Given a complaint with resolve-by Thursday 17 Dec 2026 that was resolved on Thursday 10 Dec 2026
  When the date reaches Tuesday 15 Dec 2026
  Then no alert is raised
```

Still `[OPEN]`, and the AI should say so: what "2 working days from breaching" means exactly (this answer reads it as "2 working days left, counting the resolve-by day"); how the supervisor is alerted (screen, email, SMS), which supervisor, whether the alert also applies to the 1-day acknowledgement deadline, and at what time of day.

## What the lab rehearsal showed (1 Dec, real runs)

Facilitator copies are in [examples/](../../../../examples/) (`lab-a-*`, `lab-b-*`).

- **Pair A (stories):** it flagged on its own that FR-009 has no acceptance criterion and FR-007's can't be tested, and it raised open questions instead of inventing the alert details. It also split FR-009 into two stories (staff screens and the mobile app). Ask the pair whether that split is justified.
- **Pair B (process map): the invented rule spread.** The map took RULE-05 (auto-closure after 5 working days) as a real rule, asked whether it ends the process (Q-11), and didn't question whether the rule exists. **Use this in the swap review:** an unchecked invented rule doesn't stay in one document; it flows into the next deliverable.
