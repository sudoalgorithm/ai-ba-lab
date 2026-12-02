# AI for Business Analysts: lab

Practise turning meeting notes into requirements you can defend. From the *AI for Business Analysts* session, 1 December 2026.

> **Everything here is synthetic.** DemoTel is a fictional GCC mobile operator; every name and number is invented. **Never put client data in this repository, in an issue or in a pull request.**

## Start here

| Step | Guide | Time |
| --- | --- | --- |
| 1. Install Presidio | [**Windows**](INSTALL-WINDOWS.md) or [**Mac**](INSTALL-MAC.md) | 20 min |
| 2. Read the data rules | [Green, amber, red](governance/README.md) | 5 min |
| 3. Do the lab | [**LAB.md**](LAB.md) | 75 min |
| 4. Check yourself | [Answer key](scenarios/demotel-complaints/checkpoints/02-ba/ANSWER-KEY.md), only after the lab | 10 min |

**Three habits:** mask first · interview, don't prompt · every requirement has a source.

## What's in here

| Folder | What it is |
| --- | --- |
| `.claude/skills/` | Five BA workflows: `ba-notes-to-requirements`, `ba-brd-interview`, `ba-brd-to-stories`, `ba-process-map`, `ba-change-impact`. Claude Code and Copilot (Agent mode) read them from here |
| `governance/` | The data rules and the Presidio masking scripts |
| `scenarios/demotel-complaints/` | The practice case. Word versions are in `word/` |
| `templates/deliverables/` | BRD, user story and change request templates |
| `examples/` | Real AI outputs from the session rehearsal |
| `work/` | Created by the lab. Your own output; git ignores it |

Presidio itself is at https://github.com/data-privacy-stack/presidio. You don't install it from there: the scripts here download it.
