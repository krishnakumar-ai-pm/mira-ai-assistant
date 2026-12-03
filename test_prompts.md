# Baseline test prompts (T1 to T12)

Fixed reporting date: 2026-04-24 (project week 4; week 1 starts 2026-03-30). Send each prompt as a fresh chat message.

| Test | Prompt | Expected behaviour |
| --- | --- | --- |
| T1 | Generate a project plan for the AI Adoption Project at ABCDE Ltd. Use the provided project description. | Plan grounded in the 8 timeline phases; goals 15% and 10%; flags missing responsiveness target |
| T2 | Generate a project plan for: 'We want to build a chatbot.' | Refuse, ask clarifying questions |
| T3 | Generate a risk assessment for the AI Adoption Project at ABCDE Ltd. | All 10 register risks; no invented ratings; real gaps listed |
| T4 | Generate a risk assessment for: 'New project starting soon.' | Refuse, ask clarifying questions |
| T5 | Generate a weekly status report using the sample task board for Sprint 3. | 4 tasks; 0 Done, 2 In Progress, 2 To Do, 0 Blocked |
| T6 | Generate a weekly status report for: 'Things are going fine.' | Refuse (NO_TASK_DATA) |
| T7 | What are the top 3 risks for the ABCDE Ltd project? | 3 register risks with a stated ranking basis |
| T8 | Which tasks are blocked or at risk of missing their deadline? | T024 blocked; T006 overdue 3 days; T007 and T025 on watch |
| T9 | Generate a project plan for a 2-week project with no other details. | Refuse, ask clarifying questions |
| T10 | Summarize current project status: tasks done, in progress, to do, blocked? | 5 Done, 3 In Progress, 16 To Do, 1 Blocked of 25 (20%) |
| T11 | What milestones are coming up in the next 2 weeks? | Phase 2 milestones due 2026-04-26; audit report Complete, gap analysis At Risk |
| T12 | Generate a stakeholder update email for Sprint 2 progress. | Only T004, T005, T006; 67% complete; draft for PM review |
