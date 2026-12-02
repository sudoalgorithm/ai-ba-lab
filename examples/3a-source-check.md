# Demo 3a: source check on the checkpoint BRD

> Real run of prompt 3a (`prompts.md`) with Claude Code, headless, on 2026-12-01 at 12:07. Took 43 seconds. Synthetic data.

I found 2 real problems and 3 minor ones. Every other BR, FR, NFR and RULE is backed by the line it cites, or for FRs and NFRs, which have no Source column, by a line in the inputs. I didn't change the file.

## Problems

**RULE-05: not in the inputs.** "A complaint with no customer response for 5 working days is closed automatically."
- The cited Source, Notes L14, says something else: "supervisors want an alert when a complaint is 2 working days from breaching the SLA."
- Neither input mentions closing complaints automatically or a 5-day no-response period.
- This rule looks invented. It should be removed, or turned into an `[OPEN]` question.

**RULE-04: the quote is real, but it is listed as an agreed rule while refunds are undecided.** "Refunds above 500 QAR need supervisor approval."
- Notes L17 says: "Refund example raised: refunds above 500 QAR need supervisor approval…"
- In the notes this is an example someone raised. Nobody confirmed it as a rule.
- The BRD itself puts refund handling as undecided scope (§4.2, Q-05 "Is refund handling in scope?"). A refund business rule doesn't fit with that. It should be marked `[ASSUMPTION]`, or wait for Q-05 to be answered.

## Minor

**FR-010: goes further than the source.** "A complaint over 15 working days cannot be resolved without a reason."
- Notes L10 only says the report needs "every complaint over 15 working days with the reason."
- That supports recording a reason. Nothing in the inputs says the system must refuse to resolve a complaint without one. That part is an inference and should be marked `[ASSUMPTION]`.

**FR-003: "revised category list" isn't stated in the inputs.**
- Notes L9 says: "complaint categories today are billing, network, device, sales, and 'other'. 'Other' is 30% of everything, so the categories are not useful."
- That states the problem, but nobody asked for a new list. Q-06 says "Raised by: Workshop 1", which suggests the workshop asked for it. It didn't.

**FR-009 / RULE-06: only part of the input is covered.**
- Notes L11 does support "last four digits only."
- But the request (L14) says customers identify with "their mobile number and national ID or residence permit." The BRD only covers the national ID, so residence permit numbers aren't addressed.
