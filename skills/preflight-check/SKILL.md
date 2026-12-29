---
name: preflight-check
description: Verify the current project has current Flight Control methodology files, crew definitions, and migrations for the installed mission-control plugin version. Reports a full drift diagnosis and offers to run init-project to remediate. Run after updating the plugin.
---

# Preflight Check

Verify the current project's `.flightops/` is current with the installed mission-control plugin. Reports findings and offers to run `/mission-control:init-project` to remediate.

The SessionStart hook surfaces drift in one line; this skill is the full diagnosis. It never changes anything itself.

## When to Use

- After updating the mission-control plugin, in each project you work on
- When the SessionStart drift notice appears and you want the details before remediating
- When onboarding to a project whose setup may be stale

## Conventions

- The **project** is the current working directory.
- `${SKILL_DIR}` is the directory this SKILL.md was loaded from inside the installed plugin.

## Workflow

### Phase 1: Check the Project

1. **Confirm the current working directory is a project root.** If it is not, STOP and ask the user to run the skill from the project's root.
2. **Run the drift detector**:
   ```bash
   bash "${SKILL_DIR}/../init-project/check-drift.sh" \
     "${SKILL_DIR}/../init-project" \
     ".flightops"
   ```
3. **Read the output.** Every line except `current` and `agent-crews:present` needs `/mission-control:init-project`.

### Phase 2: Report

Present a summary:

> **Preflight Status**
>
> | Check | Status | Detail |
> |-------|--------|--------|
> | Methodology files | outdated | `FLIGHT_OPERATIONS.md` differs from installed plugin |
> | Crew files | 1 missing | `behavior-tests-execution.md` not found |
> | Migrations | 2 pending | 005 (Git Conventions), 006 (Squawks) |
>
> **This project needs attention.** / **This project is current.**

For each pending migration, include its one-line user message from `${SKILL_DIR}/../init-project/migrations.md` so the user knows what remediation will change.

### Phase 3: Remediate

If anything needs attention:

> "Want me to run `/mission-control:init-project` now to bring this project current?"

On yes, read `${SKILL_DIR}/../init-project/SKILL.md` and run it from Step 2, reusing the detector output you already have. The report listed every pending migration's user message, so this yes is the confirmation Step 3 asks for; do not ask again, except for a question a migration's own actions need answered.

On no, stop after the report. Mention crew files that differ from the defaults only as information: projects customize them.

If the project is current, say so in one line and stop.
