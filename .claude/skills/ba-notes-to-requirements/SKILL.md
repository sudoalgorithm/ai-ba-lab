---
name: ba-notes-to-requirements
description: Turn masked meeting notes or a workshop transcript into candidate requirements, decisions, and open questions. Use after a stakeholder meeting, discovery workshop, or interview.
---

# Meeting notes to requirements

## Step 0: Data check

Meeting notes and transcripts almost always contain names, phone numbers, and client detail.

1. Ask the BA to confirm the notes have been masked with `uv run governance/presidio/mask.py <file>` and reviewed by them.
2. If you see an ID number, phone number, email, or IBAN, stop and ask them to mask the file first.
3. Refer to people by role ("Finance manager"), not by name, in your output.

## Step 1: Read and extract

Read the notes (file path or pasted text) and the current BRD if `work/<slug>/01-brd.md` exists. Extract:

| Type | What to look for |
| --- | --- |
| Candidate requirements | Needs, "we must", "users should be able to", pain points that imply a need |
| Business rules | Limits, conditions, calculations, deadlines |
| Decisions | Things the group agreed |
| Open questions | Unanswered questions, disagreements, "we'll check" |
| Actions | Who will do what by when |
| Risks and assumptions | Worries, dependencies, "assuming that…" |

Quote or reference the line in the notes for every item, so the BA can check it. Never add items that are not in the notes.

## Step 2: Compare with the BRD

If a BRD exists, label each candidate requirement: **New**, **Already covered by FR-xxx**, or **Conflicts with FR-xxx** (explain the conflict).

## Step 3: Output

Produce a Markdown summary with one table per type, then:

- the conflicts and gaps that need a decision, ordered by impact;
- suggested questions for the next meeting;
- an offer to merge the accepted items into `01-brd.md` (do this only after the BA says which items to accept).

Save as `work/<slug>/notes/<YYYY-MM-DD>-<topic>-extract.md`.
