# AIDLC Starter Template

A clean repository to start a new project with the **AI-DLC** workflow, for
[pi](https://github.com/mariozechner/pi) coding agents.

The 19 AIDLC skills are already vendored in `.pi/skills/`, the
`ask-user-question` extension in `.pi/extensions/`, and `AGENTS.md` contains the
trigger rules — so the workflow works immediately after cloning.

## What is inside

```
AGENTS.md          # AIDLC trigger rules (workflow-owned — do not edit)
GOAL.md            # Project goal — blank; the workflow fills it after plan approval
.pi/skills/        # 19 AIDLC skills (orchestrator + stages)
.pi/extensions/    # ask-user-question — structured multiple-choice questions
                     # (pi loads project-local extensions after the project is trusted)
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
   criteria. Leave it blank and the workflow writes it after you approve the
   execution plan.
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

Copy `.pi/skills/` and `.pi/extensions/` from a newer
[pi-workflows](https://github.com/shcode/pi-workflow) checkout:

```bash
rsync -a --delete <pi-workflows-checkout>/.pi/skills/ .pi/skills/
```

Keep `AGENTS.md` in sync with `template/AGENTS.md` from that checkout.

## Git notes

- `aidlc-docs/` is committed by default so design decisions and the audit trail
  travel with the repo. Add it to `.gitignore` if you prefer generated docs out
  of version control.
- `.pi/teams/`, `.pi/runs/`, and `.pi/worktrees/` are runtime state and ignored.
