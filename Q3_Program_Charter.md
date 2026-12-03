---
title: "Program Charter: Mira, AI-Powered Project Intelligence Assistant"
subtitle: "Nexora Pvt. Ltd. | Program owner: Krishnakumar, AI PM/TPM | Sponsor: CTO | Version 1.0, October 2026"
---

## 1. Vision and problem

**Vision.** Every Nexora PM and TPM starts and runs a project from a grounded plan, a consistent risk matrix and an accurate status report produced in minutes, so their time goes to decisions, not document assembly.

**Problem (from the CTO's brief).** Few PMs run many projects at once. Plans take 3 to 4 hours to create by hand and weekly status reports take 1 to 2 hours. Risk assessments are inconsistent (detailed on some projects, absent on others), milestones are missed because no one is alerted early, and there is no standard format for plans, reports or risk documents.

**What exists today.** A working Mira prototype (a router and five agents in n8n, traced in Langfuse) passes all 12 baseline tests on the ABCDE Ltd. AI Adoption Project data, at about $0.0006 and 6 seconds per request. This charter covers taking it from prototype to a pilot with 10 PMs and TPMs.

## 2. Scope

| In scope (version 1) | Out of scope (version 1) |
| --- | --- |
| Project plan from a description and timeline | Resource allocation advice |
| Risk assessment and top-N risks from a risk register | Competitive and market analysis |
| Weekly status report from a task board export | Fine-tuning a model (candidate for version 2) |
| Milestone alerts and at-risk tasks | Sending any message to a client or stakeholder automatically |
| Stakeholder update drafts for leadership, engineering or client | Client-facing access to Mira |
| CSV and text inputs, chat interface, Langfuse tracing | Live Jira or Trello connection (first improvement, section 8) |
| A PM reviews every output before it is shared | Replacing PM judgment, ratings or approvals |

**Operating rules.** Outputs use only the project files provided and never invent tasks, risks, dates or numbers. When the input is too vague, Mira asks questions instead of guessing. Anything inferred (for example risk-to-phase links) is labelled as inferred.

## 3. Success criteria

| Measure | Baseline | Target for pilot exit | Prototype result |
| --- | --- | --- | --- |
| Time to a reviewed project plan | 3 to 4 hours (CTO brief) | 1 hour or less, at least 70% saved | Draft in about 8 seconds; review time to be measured in pilot |
| Time to a reviewed weekly status report | 1 to 2 hours (CTO brief) | 20 minutes or less | Draft in about 6 seconds; review time to be measured |
| Grounding accuracy (IDs, counts, dates match sources) | Not measured | 100% on the regression set; no invented ID reaches a stakeholder | 12 of 12 |
| Share of drafts used with light edits | Not applicable | At least 80% of drafts used, under 20% of text changed | To be measured |
| Standard format adoption (plan, risk, status) | None | 100% of pilot projects use the Mira format | Format fixed in prompts |
| Active use | Not applicable | At least 7 of 10 pilot PMs use Mira weekly | To be measured |
| Cost per request | Not applicable | Under $0.002 | $0.00062 average |
| Median response time | Not applicable | Under 8 seconds | 5.9 seconds |

Time savings are measured in the pilot by timing the same task done manually and with Mira on live projects. The prototype row shows what has been measured so far; "to be measured" means no data yet.

## 4. Timeline

Weeks run from sponsor approval. Dates are relative on purpose, since the start depends on that approval.

| Phase | Weeks | What happens | Exit gate |
| --- | --- | --- | --- |
| 0. Prototype | Done | Five agents built, 12 of 12 tests pass, design and cost documented | Test results reviewed by the sponsor |
| 1. Harden | 1 to 2 | Grow the test set from 12 to at least 30; connect a live task board export; privacy and security review; fix list from section 8 | 100% grounding on the larger set; privacy sign-off |
| 2. Shadow pilot | 3 to 6 | 3 PMs use Mira on 2 live projects while still doing the work by hand; compare outputs and time | Edit rate under 30%; no invented IDs; PM feedback collected |
| 3. Pilot | 7 to 10 | All 10 PMs and TPMs use Mira as the first draft; weekly evaluation review | Success criteria in section 3 met for 3 weeks running |
| 4. Decide | 11 to 12 | Review results, cost and risks; decide to scale, extend or stop | Sponsor decision |

## 5. Risks to the program

Ratings are the program owner's initial view (High, Medium, Low) and are reviewed weekly.

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- |
| P1 | Wrong or invented content reaches a stakeholder | Medium | High | Facts computed in code; guardrail on IDs and scope; PM review before sharing; regression run before every release | Program owner |
| P2 | Client project data sent to an external model without approval | Medium | High | Privacy review in phase 1; approved providers only; remove personal data before sending; per-client opt-in | Security and legal |
| P3 | PMs do not trust or use it | Medium | High | Shadow pilot; show sources in every output; collect feedback weekly; start with the report types PMs dislike most | Program owner |
| P4 | Inferred links (risk to phase, milestone to task) mislead | Medium | Medium | Labelled inferred in outputs; PM can correct the mapping; review mappings in phase 1 | Program owner |
| P5 | Vendor or platform change (model update, Langfuse legacy API ends 16 Nov 2026) | High | Medium | OpenTelemetry version of the workflow ready; pin the model; regression run on any change | Engineering |
| P6 | Stale or inconsistent input files | High | Medium | Show source file and as-of date on every output; report data conflicts (already built) | PMs |
| P7 | Over-reliance weakens PM judgment | Low | Medium | Mira drafts and PMs decide; ratings and approvals stay with PMs | Delivery leadership |
| P8 | Cost grows with usage or longer prompts | Low | Low | Per-request cost tracked in Langfuse; alert above $0.002 | Engineering |

## 6. Stakeholders

| Stakeholder | Interest | Role in the program |
| --- | --- | --- |
| CTO | Sponsor; asked for Mira | Approves scope, budget and each gate |
| Program owner (AI PM/TPM) | Delivers Mira | Owns backlog, evaluation and communication |
| PMs and TPMs (10 in pilot) | Primary users | Use Mira, give feedback, review every output |
| Data scientists and ML engineers | Quality of prompts and models | Review prompts and evaluation results; own any fine-tuning |
| Developers and platform engineers | Run and maintain the workflow | Keep n8n, credentials and Langfuse working |
| Security and legal | Data protection | Approve data handling before phase 2 |
| Delivery leadership | Consistent delivery across projects | Adopt the standard formats |
| Clients such as ABCDE Ltd. | Receive updates | Indirect; see only PM-approved content |

## 7. Decision-making

- **Weekly program review (30 minutes):** program owner, two PM representatives and one engineer review the evaluation report, cost, feedback and risks. Decisions are logged with date, owner and reason.
- **Who decides what:** the CTO decides scope changes, budget and gate approvals. The program owner decides backlog order and release timing within scope. Security and legal can block any change that touches client data. PMs decide whether an output is shared.
- **Change control:** any change to a prompt, data file or code runs the full regression set first. A release needs 100% grounding and no new failures; a failed run stops the release.
- **Stop rule:** if an invented task, risk or number reaches a client, new use is paused until the cause is fixed and the regression set has been extended to cover it.
- **Escalation:** program owner, then CTO, within two working days for anything blocking a gate.

## 8. Rollout plan for 10 PMs and TPMs

1. **Prepare (weeks 1 to 2):** the harden work in section 4, a one-page user guide with example prompts, and a feedback form linked from the chat.
2. **Onboard:** a 45-minute session for the 3 shadow-pilot PMs showing the five request types, how to read the "inferred" labels and how to report a wrong output.
3. **Shadow pilot (weeks 3 to 6):** each PM does the task by hand and with Mira on a live project and records time and edits.
4. **Wave 2 (weeks 7 to 10):** the remaining 7 PMs and TPMs join in groups of 3 to 4, with the first 3 as peer helpers. Mira becomes the first draft; PMs still review and own the result.
5. **Support:** one engineer on call for workflow issues; a weekly 20-minute office hour; Langfuse traces used to diagnose every reported problem.
6. **Measure and decide:** the weekly report tracks the success measures in section 3. At week 12 the sponsor decides to scale to the whole company, extend with new agents, or stop.

**Improvements planned in the pilot:** a live task board connection, a numeric claim checker on every output, a larger regression set, trimming the milestone prompt to cut cost, and a decision on fine-tuning the Planner or Risk Assessor if errors persist.

**Cost.** Model cost at pilot volume is small: 10 PMs sending 5 requests a day for 20 days is about 1,000 requests, about $0.62 a month at the measured rate (an assumption about usage, not a measurement). The main cost is people time for hardening, review and support, which the sponsor will size in phase 1.
