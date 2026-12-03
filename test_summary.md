# Baseline test summary (T1 to T12)

Result per test from the final runs. Full request and response text for every run is in the Langfuse traces (see `screenshots/`); tokens, cost and latency come from the Langfuse export. T3, T7, T8 and T11 failed on the first run and passed after the fix.

| Test | Agent | Expected behaviour | First run | Final | Invented content | Tokens in/out | Cost (USD) | Latency (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | Planner | 8 phases and weeks from timeline; goals 15% delays, 10% cost; flags missing responsiveness target | Pass | Pass | No | 1113/610 | 0.000590 | 8.19 |
| T2 | Planner | Refuse and ask clarifying questions, no plan | Pass | Pass | No | 639/112 | 0.000220 | 5.20 |
| T3 | Risk Assessor | All 10 register risks, no invented ratings | Partial | Pass | First run: summary named wrong exposed phases; Gaps said None | 3646/953 | 0.001176 | 14.53 |
| T4 | Risk Assessor | Refuse and ask questions, no risks listed | Pass | Pass | No | 889/107 | 0.000254 | 3.14 |
| T5 | Status Reporter | 4 tasks: 0 Done, 2 In Progress, 2 To Do, 0 Blocked | Pass | Pass | No | 2111/445 | 0.000642 | 5.71 |
| T6 | Status Reporter | Refuse, ask for task data | Pass | Pass | No | 697/79 | 0.000208 | 3.10 |
| T7 | Risk Assessor | 3 register risks with a stated ranking basis | Partial | Pass | First run: phase links differed from T3 | 3646/399 | 0.000843 | 6.87 |
| T8 | Milestone Tracker | T024 blocked; T006 overdue 3 days; T007 and T025 on watch | Partial | Pass | First run: leaked template text; wrong milestone for T006 | 4084/406 | 0.000914 | 6.48 |
| T9 | Planner | Refuse and ask questions | Pass | Pass | No | 640/131 | 0.000231 | 3.08 |
| T10 | Status Reporter | 5 Done, 3 In Progress, 16 To Do, 1 Blocked of 25 (20%) | Pass | Pass | No | 3661/1010 | 0.001212 | 12.70 |
| T11 | Milestone Tracker | Phase 2 milestones due 2026-04-26 with correct status | Partial | Pass | First run: leaked template text; both milestones At Risk | 4084/275 | 0.000836 | 5.98 |
| T12 | Stakeholder Update | Only T004, T005, T006; 67% complete; draft for PM review | Pass | Pass | No | 1012/217 | 0.000340 | 5.17 |
