---
title: "Mira: AI-Powered Project Intelligence Assistant"
subtitle: "Q2 Build writeup: design, implementation, cost and evaluation"
author: "Krishnakumar"
---

**Result in one line:** a router plus five specialist agents in n8n answer PM and TPM questions about the ABCDE Ltd. AI Adoption Project. All 12 baseline tests pass, a typical request costs about **$0.0006** and takes about **6 seconds**, and every run is traced in Langfuse.

![Mira request path](../diagrams/architecture.png){width=100%}

## 1. Design

**Orchestration.** A single Orchestrator call (gpt-4o-mini, temperature 0) reads the request and returns `{intent, reason}` as JSON. A code node validates it and falls back to keyword rules if the JSON is bad; a switch then sends the request to one agent. Each agent has a code step that loads the project files and computes every count, date and scope before one LLM call formats the answer. A guardrail node checks the output, then Langfuse receives the trace and scores.

**Why a Router.** The five tasks need different data, prompts and checks, and each request needs only one of them. A router keeps each prompt short and testable on its own, lets agents be added without touching the others, and costs about $0.00006 per request (9% of spend). A single big prompt would load all data on every call and could not be tested per capability. A sequential chain would pay for four agents to answer a one-agent question.

**Tool choices.**

| Need | Tool | Why |
| --- | --- | --- |
| Orchestration | n8n | Visual workflow the capstone reviewers can open; Code nodes hold deterministic logic |
| Model | gpt-4o-mini via HTTP | Low cost; HTTP call returns token usage for tracing |
| Grounding | Code nodes | Counts, dates, sprint scope and phase mapping are computed, not generated |
| Safety | Guardrail node | Rejects unknown task or risk IDs, enforces sprint scope, flags refusals that name tasks |
| Observability | Langfuse (OpenTelemetry and Scores API) | Per-step tokens, cost, latency and grounding scores |

**Agents.**

| Agent | Input | Output | Key rules |
| --- | --- | --- | --- |
| Planner (core) | Description, timeline | Phase plan, assumptions, gaps, open questions | Refuses with questions when scope, goals or timeline are missing; flags missing targets |
| Risk Assessor (core) | Risk register, timeline | Risk matrix or top-N | Only register risks; ranking and phase links computed in code |
| Status Reporter (core) | Task board | Weekly status, health | Counts and RAG computed in code; refuses with no data |
| Milestone Tracker (extended) | Timeline, task board | At-risk tasks, milestone status | Fixed report date 2026-04-24; status per milestone |
| Stakeholder Update (extended) | Task board, audience | Email draft | Limited to the requested sprint; always a draft for PM review |

## 2. Implementation

The three core capabilities (plan, risk assessment, status report) and two extended capabilities (milestone alerts, stakeholder updates) were built and tested one at a time as standalone workflows, then merged behind the router. The sources disagree in places, and Mira reports it: the problem statement says 3 tasks are Done where the board shows 5 (the code counts 5); Phase 8 has no tasks; the register has no ratings or owners; there is no responsiveness target.

**Observability.** Every request produces a Langfuse trace with two generations (router and agent) holding tokens, cost and latency, plus two scores: `grounding_check` and `router_keyword_agreement`.

**Baseline tests.** The 12 baseline tests were run and every output was checked line by line against the four source files. Eight passed first time; four failed and were fixed.

| Test | First run | Defect | Fix | Re-test |
| --- | --- | --- | --- | --- |
| T3, T7 risks | Partial | Model invented risk-to-phase links; summary miscounted exposed phases; top 3 had no repeatable basis | Phase links, exposure counts and ranking score computed in code | Consistent phases; top 3 R01, R04, R08 with formula stated |
| T8, T11 milestones | Partial | Leaked instruction text; milestone tied to wrong task; both milestones At Risk | Pre-built notes; milestone-to-task map; status per milestone | Audit report Complete 2/2; Gap analysis At Risk 0/1 |

Final result: **12 of 12 pass**, no invented task IDs, risk IDs, dates or numbers; the four vague prompts (T2, T4, T6, T9) were refused with questions and leaked no project data.

## 3. Cost and evaluation

Cost comes from the Langfuse export of the final runs (gpt-4o-mini, $0.15 per 1M input and $0.60 per 1M output tokens), router included.

| Measure | Result |
| --- | --- |
| **Cost per plan** (T1) | $0.00059 (1,113 tokens in, 610 out) |
| Average per request (12 tests) | $0.00062; maximum $0.00121 (whole-project status); about $0.62 per 1,000 requests |
| Refusals vs full answers | $0.00023 vs $0.00082 on average |
| Time | Median 5.9 s; longest 14.5 s (full risk assessment) |
| Cost of the reliability fix | About 40 to 60% more per request on T3, T7, T8 and T11 (more input tokens) |

**Evaluation strategy.** The 12 tests are the regression set, re-run after every change. Metrics and targets: grounding accuracy 100% (result 12 of 12, from 8 of 12 on the first run), routing accuracy 100% (12 of 12; router and keyword fallback agreed on all 17 runs), refusal correctness 100% (4 of 4), cost under $0.002 per request (met), median time under 8 s (met).

**Observations.** (1) Every failure came from asking the model to derive something the sources do not contain; moving it into code fixed all four. (2) The guardrail catches wrong IDs and scope but not a wrong sentence in a summary, so outputs were also read by hand; a numeric claim checker is the next step. (3) Refusing early is the cheapest path. (4) Input tokens drive cost, so trimming duplicated facts in the milestone prompt is the first saving. (5) The evidence is 12 tests with one run each at temperature 0.1, so the set should grow before rollout.
