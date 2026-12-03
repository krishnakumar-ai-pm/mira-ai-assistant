---
title: "Q1 Ideation: AI Agent Use Cases for PM/TPM Productivity at Nexora"
subtitle: "Krishnakumar | AI PM/TPM, Nexora Pvt. Ltd. | October 2026"
---

**Context.** Nexora is a 120+ person IT services company where a few PMs and TPMs run many projects at once. The CTO's brief names five costs: plans that take 3 to 4 hours, status reports that take 1 to 2 hours, inconsistent risk assessments, milestones missed because nobody is alerted, and no standard format. The three use cases below attack those costs, in the order I would build them. In each, the agent drafts and the PM approves.

| Use case | Pain addressed | Impact | Feasibility | Data ready today | Build order |
| --- | --- | --- | --- | --- | --- |
| 1. Project intelligence assistant (Mira) | Plans, risk, status, missed milestones | High | High | Yes (four project files) | 1, built and tested |
| 2. Meeting notes to actions and decisions | Status built from meeting notes; lost actions | High | Medium | Partly (needs notes or transcripts) | 2 |
| 3. Workload and resource advisor | Overloaded team, hidden over- and under-allocation | Medium | Medium | Partly (needs several boards and capacity) | 3 |

Ratings are my own judgment from the CTO's brief, not measured values.

## Use case 1: Project intelligence assistant (Mira)

| Item | Detail |
| --- | --- |
| **Pain point** | Creating a plan from a high-level description takes 3 to 4 hours and a weekly status report 1 to 2 hours (CTO brief). Risk assessments are detailed on some projects and absent on others. Milestone problems are found in retrospectives. Every PM uses a different format. |
| **Agentic solution** | A router sends each request to one specialist: Planner, Risk Assessor, Status Reporter, Milestone Tracker or Stakeholder Update. Code computes counts, dates and scope first; the model writes the output; a guardrail checks IDs and scope; vague requests are refused with questions. |
| **Inputs** | Project description, timeline CSV, risk register CSV, task board CSV, and a plain-language request. |
| **Outputs** | Structured plan, categorized risk matrix, weekly status report with health, at-risk task and milestone alerts, stakeholder email draft for leadership, engineering or client. |
| **Success metrics** | (1) Time to a reviewed plan: 3 to 4 hours down to 1 hour or less; time to a reviewed status report: 1 to 2 hours down to 20 minutes or less. (2) Grounding accuracy: 100% of task IDs, risk IDs, counts and dates match the source files. (3) Early warning: at-risk milestones flagged at least one week before their due date, tracked against what was caught in retrospectives. |
| **Knowledge base needed** | The project's own files (description, timeline, risk register, task board); the standard plan, risk and status templates; the rules for health ratings; later, past projects' risk registers. |
| **Status** | Built. 12 of 12 baseline tests pass; about $0.0006 and 6 seconds per request. |

## Use case 2: Meeting notes to actions and decisions

| Item | Detail |
| --- | --- |
| **Pain point** | Status reports are compiled from task boards and meeting notes. Decisions, action items and new risks raised in meetings are written up by hand, late, or never, so the board drifts from reality and owners miss what they agreed to. |
| **Agentic solution** | A pipeline agent reads the notes or transcript and extracts decisions, action items (owner, due date), and risks raised. A second step compares each action with the current task board and proposes: create a task, update a task, or flag a conflict. The PM approves each proposed change; nothing is written to the board automatically. |
| **Inputs** | Meeting notes or transcript, attendee list, current task board, project glossary. |
| **Outputs** | Decision log entry, action list with owner and due date, proposed task board updates, candidate risks for the register, a short summary email for attendees (draft). |
| **Success metrics** | (1) PM time to produce notes and updates per meeting: baseline measured in the first two weeks, target at least 70% lower. (2) Action-item capture: at least 95% of actions with the right owner and due date, scored against a human-labelled sample of 20 meetings. (3) Acceptance: at least 80% of proposed board changes approved without edits. |
| **Knowledge base needed** | Current task board, team roster with roles and name variants, project glossary and acronyms, past decision logs, the meeting-note template. |

## Use case 3: Workload and resource advisor

| Item | Detail |
| --- | --- |
| **Pain point** | The team is small and overloaded, and people work on several projects. PMs see one board at a time, so over-allocated and under-used people are found late, after deadlines slip. |
| **Agentic solution** | An agent merges task assignments across boards. Code computes each person's planned load per sprint against capacity; the model explains the result and suggests reassignments, each with its trade-off. The PM decides; the agent never changes assignments. |
| **Inputs** | Task boards from all active projects (assignee, sprint, due date, estimate), team capacity and leave, skills list, project priorities. |
| **Outputs** | Load table by person and sprint, over- and under-allocation alerts, suggested reassignments with reasons, a weekly staffing summary for delivery leadership. |
| **Success metrics** | (1) Sprints where any person is planned above capacity: reduced by at least half after 8 weeks, from a baseline measured in the first two weeks. (2) Load accuracy: computed load within 5% of timesheet or board data. (3) PM time for the weekly staffing review reduced by at least 50%. |
| **Knowledge base needed** | Team roster and skills, working hours and leave calendar, effort estimates or a sizing convention, project priority list, capacity rules (for example maximum share of a person's time per project). |

## Why this order and what could go wrong

Use case 1 comes first because the data exists, the outputs can be checked against source files, and the pain is stated by the CTO. Use case 2 reuses the same board and the same human approval pattern. Use case 3 needs data from several projects and capacity information that is not yet collected, so it is last. Shared risks across all three are private client or staff data leaving the company, plausible but wrong output, and low adoption; the answers are the same as in the program charter: compute facts in code, require PM approval, label anything inferred, and measure with a regression set.
