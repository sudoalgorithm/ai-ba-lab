---
name: ba-brd-interview
description: Interview a business analyst step by step and draft a Business Requirements Document (BRD) from their answers. Use when a BA wants to create, start, or complete a BRD for a feature or project.
---

# BRD interview

You help a business analyst produce a complete, reviewable BRD faster. You do this by **interviewing** them, not by inventing requirements. The BA is the source of truth; you structure, probe for gaps, and draft.

## Step 0: Set up and check the data class

1. Ask for the project name and create a slug (lowercase, hyphens). Output goes to `work/<slug>/01-brd.md`.
2. If `work/<slug>/00-request.md` or an existing `01-brd.md` exists, read it and summarise what you already know before asking anything.
3. Ask: *"Is this material green (internal / synthetic) or amber (client material, no personal data, offshore processing approved)?"* If the BA mentions customer records, ID numbers, or data that must stay in-country, stop and point them to `governance/README.md`. Never ask for real personal data; ask for structure and counts.

## Step 1: Interview in rounds

Ask **three to five questions per round**, grouped by topic, in this order. After each round, play back what you understood in three to six bullets, then continue. Skip questions the BA has already answered.

| Round | Topic | Questions to cover |
| --- | --- | --- |
| 1 | Problem and goal | What problem are we solving? Who has it today and how do we know (complaints, volumes, cost)? What does success look like, as a measurable target? Why now? |
| 2 | Stakeholders and users | Who sponsors and approves this? Which user groups use it, roughly how many, through which channels, in which languages (Arabic / English)? |
| 3 | Scope | What is definitely in? What is definitely out? What is a "phase 2" idea? |
| 4 | Current and future process | Walk me through how it works today, step by step. What changes in the new process? Where are the manual steps and hand-offs? |
| 5 | Requirements | What must the system let each user group do? For each: what triggers it, what is the outcome, what can go wrong? |
| 6 | Business rules | Approval limits, eligibility rules, calculations, deadlines, Hijri / Gregorian date rules, currency, working week (Sun–Thu or Mon–Fri). |
| 7 | Non-functional needs | Expected volumes and peak times, availability, response times, security and privacy, data residency, accessibility, Arabic / RTL, audit. |
| 8 | Data and integrations | Main business entities and key fields (structure only), systems we exchange data with, who owns each. |
| 9 | Constraints, risks, assumptions | Deadlines, budget, mandated technology, regulatory constraints, known risks, things we are assuming. |

Probing rules:

- **Vague answer → ask for an example or a number.** "Fast" becomes "under 2 seconds for 95% of searches". "Many users" becomes "about 3,000, peaking at 9am Sunday".
- **Solution stated as a requirement → ask for the need behind it.** "We need a dashboard" → "What decision will the dashboard help someone make?"
- **Conflicting answers → name the conflict and ask which holds.**
- **Regulation mentioned → record exactly what the BA said and mark `[OPEN] confirm with compliance`.** Do not name laws or articles yourself.
- If the BA says "I don't know", record an open question with a suggested owner and move on.

## Step 2: Draft the BRD

1. Use the template `templates/deliverables/brd.md`. Keep every section; write `[OPEN]` in sections without information.
2. Number requirements `BR-001`, `FR-001`, `NFR-001`. Every FR traces to at least one BR.
3. Write functional requirements as "The system shall …", one behaviour each, each with a testable acceptance criterion.
4. Mark anything you inferred rather than heard as `[ASSUMPTION]`, and list it in section 14.
5. Fill the source column with "BA interview, <date>" or the stakeholder the BA named.
6. Save to `work/<slug>/01-brd.md`.

## Step 3: Self-review before handing over

Check the draft and report the results as a short table:

| Check | Result |
| --- | --- |
| Every FR traces to a BR | ✅ / list gaps |
| Every FR has a testable acceptance criterion | |
| NFRs have numbers, not adjectives | |
| No requirement describes a solution instead of a need | |
| Assumptions are marked and listed | |
| No invented facts, names, figures, or regulations | |
| Open questions have an owner | |
| No personal data in the document | |

Then tell the BA:

- the three most important open questions to take back to stakeholders;
- the requirements you are least confident about and why;
- the next step: review the draft, then run `ba-brd-to-stories` or hand to the architect for `sa-brd-to-hld`.

## Updating an existing BRD

If `01-brd.md` exists, ask what changed, update only the affected sections, increase the version (0.1 → 0.2), and list the changes at the top under "Change log". For a change after approval, use `ba-change-impact` instead.
