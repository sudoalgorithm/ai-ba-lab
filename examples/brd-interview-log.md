# BRD interview log: DemoTel complaint tracking

> **Real run of the `ba-brd-interview` workflow on 2026-12-01. Synthetic.** The AI asked the questions the skill prescribes. Every BA answer below is pasted verbatim from the presenter's answer card (answer card). Two rounds only, then the BA stopped the interview. Data class: 🟢 green.
>
> Output of this run: [01-brd.md](01-brd.md). In a normal run the skill saves to `work/demotel-complaints/01-brd.md`; for the demo it is kept here as the fallback.

## Step 0 · Set-up and data class

**AI:** What is the project name, and is this material green (internal / synthetic) or amber (client material, no personal data, offshore processing approved)?

**BA:**
> Project: DemoTel complaint tracking, slug demotel-complaints. The material is green: synthetic workshop data. Read scenarios/demotel-complaints/00-request.md and scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md first.

**AI (what I already know, before asking anything):**

- Slug `demotel-complaints`. Data class 🟢 green, synthetic. The notes are masked and BA-reviewed; masking tokens (person, phone, ID, IBAN, email) stay masked and are not copied into the BRD.
- The customer-care director asked for one complaint-tracking capability across all channels, with SLA alerts and a monthly regulator report. Phase 1 goes live in about four months.
- About 18,000 complaints a month, four channels (call centre 60%, app 25%, branches 10%, social media 5%).
- A regulator deadline of 1 working day to acknowledge and 15 working days to resolve, Sunday to Thursday week, was stated in the kick-off. I will record it as stated and mark it `[OPEN] confirm with compliance`.
- Workshop 1 adds: complaint history on one screen, a useless "Other" category (30%), regulator report contents, ID shown as last four digits only, a CRM API limit of 50 requests per second, SMS on logging and resolution, a supervisor alert 2 working days before breach, and an undecided social-media scope.

## Round 1 · Problem and goal

**AI asked:**

1. In your own words, what problem are we solving, and who has it today?
2. How do we know: what volumes, evidence or cost can you point to?
3. What does success look like, as a measurable target? For example, a number you would report to the sponsor after go-live.
4. Why now? What drives the date?

**BA answered (verbatim from the card):**

| # | Answer |
| --- | --- |
| 1 | Complaints come in through the call centre, the app, branches and social media, and are tracked in spreadsheets and email. We miss SLA deadlines, can't tell the regulator how many we closed on time, and customers repeat their story on every call. One customer called five times about the same billing error last month. |
| 2 | About 18,000 complaints a month, with peaks after the billing runs on the 1st and 15th and after network incidents. "Other" is 30% of all complaints. The monthly regulator report takes two people three days. |
| 3 | I don't know. The director hasn't given us a target yet. |
| 4 | Phase 1 must go live before the next regulatory reporting cycle, in about four months. |

**Probing:** Answer 3 is "I don't know". Per the skill, I did not suggest a target. Recorded as open question Q-01, owner: customer-care director (sponsor). Moved on.

**AI playback, Round 1:**

- The problem: complaints from four channels are tracked in spreadsheets and email, so SLA deadlines are missed, on-time closure cannot be reported to the regulator, and customers repeat their story on every call.
- Evidence: about 18,000 complaints a month, peaking after the billing runs on the 1st and 15th and after network incidents; "Other" is 30% of complaints; the monthly regulator report takes two people three days; one customer called five times about the same billing error.
- Success target: none yet. `[OPEN]` Q-01 for the customer-care director. I will not put any target in the BRD.
- Driver: phase 1 must be live before the next regulatory reporting cycle, in about four months.

## Round 2 · Stakeholders and users

**AI asked:**

1. Who sponsors this, and who approves (signs off) the BRD?
2. Which user groups will use the complaint capability?
3. Roughly how many users are in each group?
4. Through which channels do complaints and users come in?
5. In which languages, Arabic, English or both?

**BA answered (verbatim from the card):**

| # | Answer |
| --- | --- |
| 1 | The customer-care director is the sponsor. I don't know who signs off the BRD. |
| 2 | Call-centre agents, call-centre supervisors, the compliance officer, branch staff, customers using the mobile app, and the social-media team (a separate team). |
| 3 | I don't know the number of agents or supervisors. Volume is about 18,000 complaints a month. |
| 4 | Call centre 60%, mobile app 25%, branches 10%, social media 5%. Agents use the CRM all day. |
| 5 | Arabic and English. The app is used mostly in Arabic. |

**Probing:** Two "I don't know" answers. BRD approver recorded as Q-02 (owner: customer-care director). Number of agents and supervisors recorded as Q-03 (owner: call-centre supervisor). The social-media team is listed as a user group, but Workshop 1 notes, line 15, say social media in phase 1 is not decided. I named the conflict; it stays `[OPEN]` as Q-04 rather than being resolved by me.

**AI playback, Round 2:**

- Sponsor: the customer-care director. BRD sign-off: unknown, `[OPEN]` Q-02.
- Six user groups: call-centre agents, call-centre supervisors, the compliance officer, branch staff, customers on the mobile app, and the separate social-media team.
- User numbers: unknown for agents and supervisors, `[OPEN]` Q-03. Complaint volume about 18,000 a month.
- Channels: call centre 60%, mobile app 25%, branches 10%, social media 5%. Agents work in the CRM all day.
- Languages: Arabic and English; the app is used mostly in Arabic, so Arabic right-to-left layout matters for the app.
- Conflict carried forward: the social-media team is a user group, but social media in phase 1 is undecided (Workshop 1 notes, line 15).

## End of interview

**AI:** Next is Round 3, scope: what is definitely in, what is definitely out, and what is a phase 2 idea?

**BA:**
> Stop the interview here and draft the BRD from what you have. Mark everything else [OPEN].

**AI:** Stopped after two rounds. Rounds 3 to 9 (scope, process, requirements, business rules, non-functional needs, data and integrations, constraints) were not asked. The draft uses only the two rounds above, the kick-off request and the masked Workshop 1 notes; everything else is `[OPEN]`. Draft saved as [01-brd.md](01-brd.md).
