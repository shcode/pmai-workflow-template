# AIDLC Starter Template

A clean repository to start a new project with the **AI-DLC** workflow, for
[pi](https://github.com/mariozechner/pi) coding agents.

The 19 AIDLC skills are already vendored in `.pi/skills/` and `AGENTS.md`
contains the trigger rules — so the workflow works immediately after cloning.

The `questionnaire` tool (structured multiple-choice questions) is an
*extension*, and extensions are installed per machine, not per project: pmai
provisions it in the shared pi home for every board session. For a plain
checkout, install the same file once with
`cp pmai-qna.ts ~/.pi/agent/extensions/` — do not vendor it here, because pi
loads project and global extensions together and refuses to start when a tool
name is registered twice.

## What is inside

```
AGENTS.md          # AIDLC trigger rules (workflow-owned — do not edit)
GOAL.md            # Project goal — blank; inception fills it (via a questionnaire)
.pi/skills/        # 19 AIDLC skills (orchestrator + stages)
aidlc-docs/        # Generated workflow artifacts (state, progress, audit, designs)
```

## Start a project from this template

```bash
git clone <this-repo-url> my-app
cd my-app
rm -rf .git && git init -b main   # start a fresh history
```

Or press **Use this template** on GitHub.

Then:

1. Optionally fill in `GOAL.md` — summary, requirements, constraints, success
   criteria. Leave it blank and the workflow fills it at the end of inception,
   after a short questionnaire.
2. Replace this README with your project's README.
3. Start pi and describe the work:

```
Build a REST API for invoice management
```

Or load the workflow manually: `/skill:aidlc-orchestrator`.

Workspace Detection treats an empty project as **greenfield** and starts at
Requirements Analysis. State and design documents are written to `aidlc-docs/`.

## Resume later

If `aidlc-docs/aidlc-state.md` exists, the session resumes where it left off
("resume", "continue", "pick up", "where were we").

## Updating the workflow

This repository **is** the canonical source of the skills. Products that embed
the workflow (pmai) clone it read-only and copy `.pi/skills/` into the project,
so update here first and let consumers pick the change up on their next
materialisation:

```bash
rsync -a --delete <this-repo>/.pi/skills/ .pi/skills/
cp <this-repo>/AGENTS.md AGENTS.md   # only if your copy is unmodified
```

Use a version tag for consumers that pin (pmai shows the board's template
version and offers an update when a newer tag exists).

## Git notes

- `aidlc-docs/` is committed by default so design decisions and the audit trail
  travel with the repo. Add it to `.gitignore` if you prefer generated docs out
  of version control.
- `.pi/teams/`, `.pi/runs/`, and `.pi/worktrees/` are runtime state and ignored.
