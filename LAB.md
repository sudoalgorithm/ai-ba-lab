# Lab: from messy notes to requirements you can defend

About 75 minutes, alone or in pairs. Everything is synthetic (🟢). Don't add client material.

**Before you start:** finish the [Windows](INSTALL-WINDOWS.md) or [Mac](INSTALL-MAC.md) install. Open this folder in VS Code, then open **Copilot Chat** in **Agent** mode with a Claude model, or run `claude` in the terminal. Don't open the answer key yet.

## 1. Mask the notes (15 min)

Read the [raw notes](scenarios/demotel-complaints/stakeholder-notes.md) ([Word version](scenarios/demotel-complaints/word)). In the VS Code terminal (Windows and Mac):

```text
uv run governance/presidio/show_mask.py scenarios/demotel-complaints/stakeholder-notes.md --full --out work/demotel-complaints/my-notes.masked.txt
```

Open `work/demotel-complaints/my-notes.masked.txt` and **read every line**.

- [ ] Find the personal data Presidio missed. There are seven places.
- [ ] Fix them by hand. Replace a speaker's name with their **role**.
- [ ] Compare with the [reviewed copy](scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md).

**Word files:** this masks a `.docx` directly. Check the `.found.docx` it creates: anything not in red was not masked.

```text
uv run governance/presidio/mask_docx.py "scenarios/demotel-complaints/word/02 DemoTel - Workshop 1 notes (UNMASKED).docx" --outdir work
```

## 2. Notes to requirements (10 min)

From here on, use the reviewed copy, so everyone has the same line numbers. Paste into the AI chat:

```text
Use the ba-notes-to-requirements workflow. Project slug demotel-complaints; the notes are scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md, synthetic, masked with Presidio and reviewed by me; there is no BRD yet. Give every item its line number in the notes.
```

- [ ] Open three of the line numbers it cites. Do they say what it claims?
- [ ] Did it leave the social-media disagreement open, or pick a side?

## 3. Review a colleague's BRD (15 min)

Read [the BRD](scenarios/demotel-complaints/checkpoints/02-ba/01-brd.md), sections 8 and 10. It has **three planted weaknesses**. Look for them yourself first (5 minutes), then paste:

```text
Check scenarios/demotel-complaints/checkpoints/02-ba/01-brd.md against its inputs: scenarios/demotel-complaints/00-request.md and scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md. For every BR, FR, NFR and RULE, say whether its Source really supports it: quote the line, or say "not in the inputs". List only the problems. Don't change the file.
```

- [ ] Which did you find, which did the AI find, and which did you both miss?
- [ ] Which of its findings are judgement calls that are yours to make?

## 4. Choose A or B (25 min)

### A. BRD to user stories

```text
Use the ba-brd-to-stories workflow. Slug demotel-complaints; the BRD is scenarios/demotel-complaints/checkpoints/02-ba/01-brd.md (synthetic, green); in this release only FR-002, FR-007 and FR-009; a story must fit in one two-week sprint; backlog tool Azure DevOps. Write the stories with Gherkin acceptance criteria (main path, an alternative path, a failure or validation case), the coverage table, and the CSV.
```

- [ ] Are missing details marked `[OPEN]`, or invented?
- [ ] Does every story name its FR and BR?
- [ ] Are the dates real working days (Sunday to Thursday)?

### B. Process map: complaint escalation

```text
Use the ba-process-map workflow for the DemoTel complaint escalation process, slug demotel-complaints. The material is synthetic (green). Read scenarios/demotel-complaints/checkpoints/02-ba/01-brd.md and scenarios/demotel-complaints/checkpoints/02-ba/stakeholder-notes.masked.md first, and skip questions they already answer. Ask me your questions in rounds.
```

Answer from this card only. Anything else: **"I don't know, mark it [OPEN]"**.

| If it asks about | Answer |
| --- | --- |
| Start and end | It starts when a complaint is logged by any channel. It ends when the complaint is resolved, or escalated to the regulator after 15 working days. |
| Roles and systems | Agent, call-centre supervisor, compliance officer, customer. Systems today: CRM, shared Excel file, email, SMS gateway. |
| Steps today | The agent searches the CRM by mobile number, checks the shared Excel file, records the complaint in a spreadsheet or email. SLA dates are tracked by hand. Deadlines are missed. |
| Escalation today | I don't know the exact steps. Supervisors find out about late complaints too late. |
| Regulator report | Two people spend three days each month compiling it: counts by category, channel and resolution time, plus every complaint over 15 working days with the reason. |
| To-be | One record for every channel. SLA dates calculated on the Sunday–Thursday week. The supervisor gets an alert 2 working days before a breach. A reason is recorded for complaints over 15 working days. The report comes from the data. The customer gets an SMS when the complaint is logged and resolved. |
| Volumes and times | About 18,000 complaints a month, with peaks after billing runs (1st and 15th) and network incidents. Other times: I don't know. |

- [ ] Roles in the swimlanes, not names?
- [ ] Are times nobody gave you marked `[OPEN]` or `[ESTIMATE]`?
- [ ] Did it use a rule from the BRD that you know is wrong?

## 5. Review (10 min)

Swap with a colleague, or review your own work.

| Check | Yes / No / Where |
| --- | --- |
| Every item traces to an FR, a BR or a line in the notes | |
| Acceptance criteria have real values and a clear pass or fail | |
| Nothing was invented: no rule, figure, time or role | |
| Gaps are `[OPEN]`, with a question and an owner | |
| No personal names or personal data | |

Write down the one thing you would fix before sending it to a client. Then open the [answer key](scenarios/demotel-complaints/checkpoints/02-ba/ANSWER-KEY.md) and compare with [examples](examples/).

Your output stays in `work/`, which git ignores.
