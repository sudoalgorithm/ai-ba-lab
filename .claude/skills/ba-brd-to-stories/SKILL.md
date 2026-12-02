---
name: ba-brd-to-stories
description: Convert an approved or draft BRD into user stories with Gherkin acceptance criteria, traced to requirement IDs. Use when a BA or product owner needs a backlog from a BRD.
---

# BRD to user stories

## Step 1: Read the inputs

1. Read `work/<slug>/01-brd.md`. If it is missing, ask for the path or suggest running `ba-brd-interview` first.
2. Read `work/<slug>/04-ux-spec.md` if it exists, to reference screens (`SCR-`).
3. Ask: which requirements are in this release? Story size limit (for example, fits in one sprint)? Backlog tool (Jira, Azure DevOps) so the format can be imported?

## Step 2: Write the stories

For each in-scope FR, write one or more stories using `templates/deliverables/user-stories.md`:

- **Format:** As a `<user group from the BRD>`, I want `<capability>`, so that `<benefit linked to a BR>`.
- **Acceptance criteria:** Gherkin `Given / When / Then`. Cover the main path, at least one alternative path, and at least one failure or validation case. Include business rules (`RULE-`) and relevant NFRs (for example, Arabic display, response time).
- **INVEST:** independent, negotiable, valuable, estimable, small, testable. Split stories that cover more than one user goal or more than one business rule set.
- **Traceability:** each story lists the FR and BR it implements.
- Do not add behaviour that is not in the BRD. If a story needs a decision the BRD does not cover, add `[OPEN]` and a question.

## Step 3: Check coverage

Produce a coverage table: every in-scope FR → story IDs. List FRs without stories and stories without an FR.

## Step 4: Save and hand over

Save to `work/<slug>/02-user-stories.md`. If the BA wants an import file, also produce `02-user-stories.csv` with columns: `Summary, Description, Acceptance Criteria, Labels, Traces To`.

Tell the BA the stories that are largest or least certain, and suggest a refinement session with developers and testers before estimation.
