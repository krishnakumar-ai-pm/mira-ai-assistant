---
title: "Reflection and Next Steps: Mira"
subtitle: "Krishnakumar | AI PM/TPM, Nexora Pvt. Ltd. | October 2026"
---

**Bottom line.** Mira's weak spot was never the model's writing; it was any fact the model had to work out itself. The traces showed where money and time go, and they point to a short, ordered list of improvements before a pilot with 10 PMs and TPMs.

## 1. What the traces showed

- **The router is cheap and reliable.** It costs about $0.00006 and 1.2 seconds per request (about 9% of spend), and the router and the keyword fallback agreed on all 17 runs.
- **Cost follows input tokens.** A full risk assessment reads 3,646 tokens and writes 953, taking 14.5 s and $0.00118. A refusal costs $0.00023 and takes about 3.6 s. Average across the 12 tests is $0.00062.
- **The reliability fix has a price.** Giving agents computed facts raised cost by about 40 to 60% on the four re-tested requests (for example risk input from 1,700 to 3,646 tokens). The trade is worth it, and the milestone prompt carries duplicated facts that can be trimmed.
- **All four failures had one cause.** Each time the model was asked to derive something the files do not contain (risk-to-phase links, a status per milestone, a note to copy). The automated grounding score was 1 on every run, including the T3 run whose summary miscounted phases, so the guardrail catches wrong IDs but not a wrong sentence.
- **The data itself disagrees.** The problem statement says 3 tasks are Done; the board has 5. Phase 8 has no tasks, the register has no ratings or owners, and no target is given for responsiveness. Mira reports these instead of hiding them.

## 2. Improvement plan

| Order | Improvement | Why | Measure |
| --- | --- | --- | --- |
| 1 | Numeric claim checker on every output | Catches wrong counts in prose, the gap the guardrail has | Zero mismatches on the regression set |
| 2 | Grow the test set from 12 to 30 or more, including prompt-injection text in task descriptions and conflicting data | Task descriptions are free text that goes into prompts | 100% grounding on the larger set |
| 3 | Connect a live task board (Jira or Trello) and show source and as-of date on every output | Removes manual exports and stale data | Output always names its source |
| 4 | Trim duplicated facts in the milestone prompt; reuse static source text | Input tokens drive cost | Milestone cost from $0.0009 toward $0.0006 |
| 5 | Let PMs enter real risk ratings and confirm the inferred links | Replaces the labelled heuristic with owned judgment | PM-confirmed mappings stored |

## 3. Link to evaluation and fine-tuning

Evaluation comes first: the 12 tests, Langfuse scores and PM edit rates form a repeatable before-and-after check. Fine-tuning is not justified yet, because the four defects were fixed in code, not by teaching the model. The case will be reopened if, after improvements 1 to 3, PMs still edit more than 20% of Risk Assessor or Planner drafts. Then the corrected drafts from the pilot become training examples, the same regression set is run before and after, and the change is kept only if grounding stays at 100% and the edit rate or the prompt size (and so cost) falls.

## 4. Privacy considerations

Prompts carry task names, assignee names and project details, so client and staff information is sent to an external model provider and stored in Langfuse (US region), including full inputs and outputs. Nexora serves clients in Europe and Asia, so data protection law and client contracts apply; legal must confirm. Before the pilot: send only the fields each agent needs, replace assignee names with roles where possible, confirm the provider's retention and no-training terms in writing, set Langfuse retention and access limits, keep API keys in the platform's credential store, get per-client opt-in, and keep the human review step so nothing reaches a client unchecked.

## 5. Rollout for 10 PMs and TPMs

Harden for 2 weeks (larger test set, privacy sign-off, user guide), run a 4-week shadow pilot with 3 PMs who do each task by hand and with Mira, then add the other 7 in two waves with the first 3 as peer helpers. A weekly 30-minute review covers accuracy, cost, edit rate and feedback. Success means at least 80% of drafts used with light edits, 7 of 10 PMs active weekly, and no invented task, risk or number reaching a client; if one does, use pauses until it is fixed and tested. The full plan and gates are in the program charter.

**What I would tell the next builder:** put every number in code, make the model explain it, and keep the PM as the approver.
