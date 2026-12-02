---
name: ba-process-map
description: Interview a BA about a business process and produce as-is and to-be process maps as Mermaid diagrams with a step table. Use when mapping, documenting, or redesigning a business process.
---

# Process mapping

## Step 1: Interview

Ask in rounds of three to five questions:

1. **Boundaries:** What starts the process? What ends it? Which roles and systems take part?
2. **Steps:** Walk through the process step by step. For each step: who does it, in which system, how long it takes, and what they need to do it.
3. **Decisions and exceptions:** Where does the path split? What happens when something is missing, rejected, or late?
4. **Pain points:** Where are delays, rework, manual copying, or paper? Rough volumes and wait times.
5. **To-be:** Which steps change, disappear, or become automated? What stays manual and why?

Use roles, not personal names. Use volumes and times as the BA gives them; mark estimates as `[ESTIMATE]`.

## Step 2: Draw

Produce for each of as-is and to-be:

1. A Mermaid `flowchart` with one subgraph per role (swimlanes), decisions as diamonds, and system steps marked with the system name.
2. A step table: `Step | Role | System | Input | Output | Time | Pain point / change`.

Keep each diagram under about 20 nodes. Split larger processes into sub-processes and link them.

## Step 3: Analyse

List: steps removed, hand-offs removed, manual steps automated, new controls, and the requirements this implies (as candidate FRs linked to the BRD if `work/<slug>/01-brd.md` exists).

## Step 4: Save

Save to `work/<slug>/03-process-maps.md`. Tell the BA to check the diagram renders (GitHub, VS Code Markdown preview, or mermaid.live) and to validate it with someone who does the process today.
