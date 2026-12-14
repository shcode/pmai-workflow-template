# AIDLC Workflow Active

This project uses the **AI-Driven Development Life Cycle** (AIDLC).

## Rules

- Read `GOAL.md` (project goal, constraints, and key decisions) before planning or writing code. If it is empty, inception fills it at the end of the phase, after a questionnaire.
- When you need answers from the user, use the structured question tool — `questionnaire` (installed in the shared pi home, not in this repository), or `ask_user_question` when your harness provides that name — instead of plain-text questions.
- For ANY software development task (coding, building, implementing, fixing), load the **`aidlc-orchestrator`** skill first — pi: `/skill:aidlc-orchestrator`; other agents: read `aidlc-orchestrator/SKILL.md` from the skills directory.
- For simple questions, explanations, or non-dev tasks, respond normally — do NOT load AIDLC.
- If `aidlc-docs/aidlc-state.md` exists, this is a **resume** — read it and present the Welcome Back prompt immediately, regardless of what the user says.
- Trigger words for resume: "resume", "continue", "pick up", "where were we", "let's go", or any dev task.
- Application code lives in workspace root ONLY. Documentation lives in `aidlc-docs/` ONLY.
