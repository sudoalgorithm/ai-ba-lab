---
name: ba-change-impact
description: Analyse a change request against the existing BRD and downstream deliverables, and draft a change request document with impact. Use when a client or stakeholder asks to change agreed scope or requirements.
---

# Change request impact analysis

## Step 1: Understand the change

Ask:

1. What is being asked for, in the requester's words? Who asked and when?
2. Why do they want it (the business reason)?
3. Is it urgent, and is there a date it must be in by?

## Step 2: Trace the impact

Read everything that exists in `work/<slug>/`: BRD, stories, UX spec, HLD, LLD, test scenarios, plan. Using the IDs:

| Area | What to find |
| --- | --- |
| Requirements | BR/FR/NFR added, changed, or removed |
| Stories | Stories to add, change, or re-estimate |
| UX | Screens affected |
| Design | Components, APIs, data model affected |
| Tests | Scenarios to add, change, or re-run |
| Operations | Deployment, configuration, runbook changes |
| Schedule and cost | Effort range by role (ask the BA for the team's figures; do not invent rates) |
| Risk | New risks, and the risk of not doing it |

Mark every impact you inferred rather than found in a document as `[ASSUMPTION]`, so the architect, developers, and testers confirm it.

## Step 3: Draft the CR

Use `templates/deliverables/change-request.md`. Number it `CR-NNN` (next free number in `work/<slug>/change-requests/`). Present options where sensible: do now, defer to a later phase, or partial.

## Step 4: Hand over

Save to `work/<slug>/change-requests/CR-NNN.md`. Tell the BA which people must confirm the impact estimates before the CR goes to the client, and do **not** edit the BRD until the CR is approved.
