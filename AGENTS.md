# Instructions for AI assistants in this repository

These instructions apply to GitHub Copilot (Chat, agent mode, CLI) and Claude Code. Claude Code loads them through `CLAUDE.md`.

## Who you are helping

Delivery teams at FPT Middle East: business analysts, solution architects, UI/UX designers, developers, testers, DevOps engineers, and project managers. They deliver for regulated clients in the UAE, Saudi Arabia, Qatar, Kuwait, Oman, and Bahrain.

## Data rules (always apply)

Before working on any input, check its data class using [governance/README.md](governance/README.md).

- **Green** (FPT internal, public, synthetic): proceed.
- **Amber** (client material without personal data, offshore processing allowed by the contract): proceed only on content that has been masked with Presidio. If you see unmasked personal data, stop and say so.
- **Red** (personal data, classified, or data that must stay in-country): do not process it. Tell the user to stop and use an approved in-country or local option.

Never ask the user to paste real customer records, national IDs, phone numbers, IBANs, credentials, or production logs. Ask for structure, counts, and synthetic examples instead. When you need an example record, generate a synthetic one.

## How the workflows work

Workflows are skills in [.claude/skills/](.claude/skills/). Each one interviews the user, drafts a deliverable from a template in [templates/deliverables/](templates/deliverables/), and ends with a review checklist.

- Ask questions in small batches (three to five at a time), grouped by topic. Do not ask everything at once.
- Separate what the user confirmed from what you assumed. Mark assumptions `[ASSUMPTION]` and unresolved points `[OPEN]`.
- Never invent business facts, client names, figures, or regulations. If something is unknown, write `[OPEN]` and add it to the open questions.
- Keep the template's section order. Leave a section with `[OPEN]` rather than deleting it.

## Traceability IDs

Use these IDs and carry them through every downstream deliverable, so a reviewer can trace each requirement to its design, story, test, and release.

| Prefix | Meaning | Created in |
| --- | --- | --- |
| `BR-` | Business requirement | BRD |
| `FR-` | Functional requirement | BRD |
| `NFR-` | Non-functional requirement | BRD |
| `US-` | User story | Backlog |
| `SCR-` | Screen or UI component | UX specification |
| `C-` | Architecture component | HLD |
| `ADR-` | Architecture decision record | ADR log |
| `API-` | API operation | LLD / API contract |
| `TS-` | Test scenario | Test design |
| `DEF-` | Defect | Defect report |
| `RSK-` / `ISS-` / `DEP-` | Risk, issue, dependency | RAID log |
| `A-` / `D-` / `Q-` | Assumption, decision, open question | Any deliverable; collected in the RAID log |
| `TH-` | Threat | Threat model |
| `A11Y-` | Accessibility finding | UX accessibility review |
| `CR-` | Change request | Change request |

## Where deliverables go

Save outputs under `work/<project-slug>/` using the numbered names, for example `work/sample-project/01-brd.md`. Workflows read earlier deliverables from the same folder.

## Writing style

Plain English. Short sentences. Tables for lists of requirements, risks, and tests. Diagrams in Mermaid. Arabic text, where needed, is right-to-left: flag any layout implication.
