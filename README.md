# Mira: AI-Powered Project Intelligence Assistant

Capstone project: a router plus five specialist agents, built in n8n with gpt-4o-mini and traced in Langfuse, that answers project-management questions about the ABCDE Ltd. AI Adoption Project.

**Results:** 12 of 12 baseline tests pass. A typical request costs about **$0.0006** and takes about **6 seconds** (median 5.9 s, longest 14.5 s). Cost per project plan: $0.00059.

![Architecture](diagrams/architecture.png)

## Submission map

| Question | Deliverable |
| --- | --- |
| Q1 Ideation | `docs/Q1_Ideation.pdf` (also `.docx`, `.md`) |
| Q2 Build Mira | `workflows/`, `docs/Q2_Writeup.pdf`, `diagrams/`, `tests/`, `screenshots/` |
| Q3 Program charter | `docs/Q3_Program_Charter.pdf` |
| Q4 Reflection | `docs/Q4_Reflection.pdf` |

## What Mira does

| Capability | Agent | Type |
| --- | --- | --- |
| Project plan from description and timeline | Planner | Core |
| Risk assessment and top-N risks from the risk register | Risk Assessor | Core |
| Weekly status report from the task board | Status Reporter | Core |
| At-risk tasks and upcoming milestones | Milestone Tracker | Extended |
| Stakeholder update email (leadership, engineering or client) | Stakeholder Update | Extended |

Design rule: anything countable or derivable (counts, dates, sprint scope, phase mapping, ranking) is computed by code before the model runs. The model formats and explains. Vague requests are refused with clarifying questions instead of guessed answers.

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/Q2_Writeup.pdf` and `.md` | The 1 to 2 page Q2 writeup (design, implementation, cost, evaluation) |
| `workflows/mira_orchestrated_v2_final_tested.json` | The workflow used for all 12 baseline tests and the Langfuse evidence (legacy Langfuse ingestion node) |
| `workflows/mira_orchestrated_v3_final_otel.json` | Upgrade path: the same agents and fixes with OpenTelemetry traces and Langfuse Scores, for after the legacy Langfuse API ends on 16 Nov 2026. Built from the tested v2 but not yet run end to end; run one prompt and confirm the trace appears before relying on it |
| `workflows/build-history/` | Earlier versions and the five standalone agent workflows (evidence of the incremental build) |
| `data/` | Project description, timeline, risk register and sample task board used as sources |
| `tests/test_prompts.md` | The 12 baseline prompts and expected behaviour |
| `tests/T1-T12_Outputs.txt` | Full text of Mira's final answer for each of the 12 baseline tests |
| `tests/test_summary.md` | Pass/fail table for T1 to T12 with first-run and final result |
| `tests/test_results.csv` | Per-test results with tokens, cost, latency and scores from Langfuse |
| `diagrams/` | Architecture diagram (PNG, SVG and Graphviz source) |
| `screenshots/` | n8n canvas and Langfuse trace list and opened trace |

## Run it

1. In n8n, import `workflows/mira_orchestrated_v2_final_tested.json` (or the v3 file after 16 Nov 2026).
2. Attach an OpenAI credential to the six nodes named `(gpt-4o-mini)`.
3. Create a Langfuse Basic Auth credential (username = public key, password = secret key; US region `us.cloud.langfuse.com`) and attach it to the Langfuse node (`Send Trace to Langfuse`; in v3 also `Send Trace to Langfuse (OTel)` and `Send Scores to Langfuse`).
4. Activate the workflow and send the prompts from `tests/test_prompts.md` in the chat.

The source data is embedded in the Code nodes, so no files need to be uploaded. The problem statement says 3 tasks are Done; the board has 5, and Mira reports the conflict. The reporting date is fixed at 2026-04-24 so results are repeatable.

## Evaluation summary

| Metric | Target | Result |
| --- | --- | --- |
| Grounding accuracy (IDs, counts, dates match sources) | 100% | 12 of 12 (8 of 12 on first run) |
| Routing accuracy | 100% | 12 of 12; router and keyword fallback agreed on 17 of 17 runs |
| Refusal correctness on vague prompts | 100% | 4 of 4 |
| Cost per request | Under $0.002 | $0.00062 average, $0.00121 maximum |
| Latency, router plus agent | Median under 8 s | 5.9 s median |

Four tests (T3, T7, T8, T11) failed on the first run because the model was asked to derive things the sources do not contain. They were fixed by computing those values in code and re-tested; details are in the writeup.

## Limitations

- 12 tests, one run each (17 runs including re-tests) at temperature 0.1; the test set should grow before wider rollout.
- Risk-to-phase links, goal threats and milestone-to-task links are inferred by the builder and labelled as inferred in the outputs. The source files do not define them.
- The guardrail checks IDs and sprint scope, not every sentence; outputs were also reviewed by hand.
- The reporting date is fixed for repeatability.
