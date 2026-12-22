---
name: init-project
description: Initialize the current project for Flight Control. Creates .flightops directory with methodology reference, artifact configuration, and crew definitions, and applies pending methodology migrations. Run before using other Flight Control skills on a new project, and after updating the mission-control plugin.
---

# Project Initialization

Prepare the current project for Flight Control by creating the `.flightops/` directory with methodology references, artifact configuration, and crew definitions.

**This skill produces documentation only.** It creates and updates `.flightops/` and the project's `CLAUDE.md`; it never modifies source files.

## When to Use

Run `/mission-control:init-project` in the project's root directory when:
- Starting to use Flight Control on a new project
- The SessionStart drift notice or `/mission-control:preflight-check` reports the project is behind the installed plugin
- Another skill indicates the reference needs to be synced

## Conventions

- The **project** is the current working directory. All paths below are relative to its root.
- `${SKILL_DIR}` is the directory this SKILL.md was loaded from inside the installed plugin. It holds the synced files, templates, defaults, and `check-drift.sh`.

## Workflow

### 1. Confirm the Project Root

Confirm the current working directory is the root of a project (a git repository or an equivalent project root). If it is not, STOP and ask the user to run the skill from the project's root directory.

### 2. Detect Drift

```bash
bash "${SKILL_DIR}/check-drift.sh" "${SKILL_DIR}" ".flightops"
```

Line 1 is the synced-file status (`missing`, `outdated`, or `current`); the other lines are crew status and pending migrations. If everything is current, say so in one line; the steps below then only fill in what is absent.

### 3. Apply Migrations

If any `migration-pending:{id}` lines appear:

1. Read only those entries from `${SKILL_DIR}/migrations.md`, e.g. `sed -n '/^### 006 /,/^---$/p'`, all in one command.
2. Ask once, in one message: list each pending migration's user message, ask whether to apply them, and include any question their actions need answered up front (such as migration 009's reporting switch).
3. On yes, apply them in ascending id order (later migrations assume earlier ones have run), then re-run the detector once. None may still be pending unless the operator declined part of it.
4. On no, warn that some skills may not work correctly until migrated, and continue with the existing layout.

### 4. Sync Methodology Files

If line 1 was `missing` or `outdated`, copy without asking; these two files are plugin-owned:

```bash
mkdir -p ".flightops"
cp "${SKILL_DIR}/FLIGHT_OPERATIONS.md" "${SKILL_DIR}/README.md" ".flightops/"
```

### 5. Configure Artifact System (New Projects Only)

**Only if ARTIFACTS.md doesn't exist**, copy the template:

```bash
cp "${SKILL_DIR}/templates/ARTIFACTS-files.md" ".flightops/ARTIFACTS.md"
```

**If ARTIFACTS.md already exists**, do not modify it — it's project-specific and may have been customized.

Then ask one question, for new projects only:

> "Flight Control can send methodology feedback upstream to the mission-control plugin as GitHub issues. You run it when you choose — typically after several missions — and it sweeps your accumulated debriefs for recurring trends, generalized so no project information leaves this repository, and never sent without your approval of the exact text. Enable that channel for this project?"

Set the upstream reporting value in the new `ARTIFACTS.md` to `enabled` or `disabled` accordingly. The template ships `unset` and the skill fails closed on it, so leaving this unanswered opts the project out — but ask rather than letting it default silently. This is the one moment the operator learns the channel exists.

### 6. Configure Project Crew

Set up phase-specific crew definitions that control how the Flight Director interacts with project-side agents.

1. **Check if `.flightops/agent-crews/` exists**

   **If missing** (first run):
   - Copy all defaults from `${SKILL_DIR}/defaults/agent-crews/` to `.flightops/agent-crews/`
   - Brief the user:
     > "Default crew has been set up for all phases. Your agent crews define who the Flight Director works with during each phase — which agents exist, their roles, models, and prompts."
   - Ask about customization:
     > "Want to customize any agent crew? (Most projects work fine with defaults)"
   - If yes: ask which crew → show current definitions → walk through changes (add/remove/modify roles, adjust prompts, change interaction protocol)
   - If no: proceed with defaults

   **If exists** (re-run):
   - Copy any missing crew files from defaults (new crews added to the methodology)
   - Ask the user:
     > "Agent crew files already exist. Default crew definitions may have been updated since your project was initialized. Want to review and update any crew files to the latest defaults?"
   - If yes: for each file, show what changed between their version and the current default, ask whether to overwrite or keep their version
   - If no: leave all existing files untouched

### 7. Update CLAUDE.md

The project's `CLAUDE.md` may be at the project root (`CLAUDE.md`) or in `.claude/` (`.claude/CLAUDE.md`). Claude Code loads either as project instructions, so check both before deciding anything. Never create a second `CLAUDE.md` next to one the project already has. `CLAUDE.local.md` holds personal, uncommitted instructions and is never a destination.

1. **If either file already has a Flight Operations section**, that file is the target. Leave the section unchanged unless migration 007 is pending, in which case replace the section's contents with the current snippet (that migration exists precisely to refresh this section), or migration 010 is pending, in which case replace only the Flight Director role paragraph. If both files have the section, Claude Code loads it twice: tell the operator, and ask which copy to keep before applying anything to it
2. **If a CLAUDE.md exists in exactly one location but has no Flight Operations section**, append the section below to that file
3. **If both files exist and neither has the section**, ask the operator which file should carry it
4. **If neither file exists**, create `CLAUDE.md` at the project root with the Flight Operations section below

The Flight Operations section:

```markdown
## Flight Operations

This project uses [Flight Control](https://github.com/msieurthenardier/mission-control) via the `mission-control` Claude Code plugin. Skills are invoked as `/mission-control:<skill>` from this project's root.

**Before any mission/sortie/flight/leg/squawk work, read these files in order:**
1. `.flightops/README.md` — What the flightops directory contains
2. `.flightops/FLIGHT_OPERATIONS.md` — **The workflow you MUST follow**
3. `.flightops/ARTIFACTS.md` — Where all artifacts are stored
4. `.flightops/agent-crews/` — Project crew definitions for each phase (read the relevant crew file)

**Flight Director role.** This session — the one the human talks to — is the Flight Director: it runs the Flight Control skills, plans directly, and orchestrates spawned crew, and never edits source itself. Spawned agents are crew, never the Flight Director. When a human says a leg is ready to implement, invoke `/mission-control:agentic-workflow`. Do not read the leg spec, plan execution steps, or execute commands directly — the skill orchestrates separate Developer and Reviewer agents and emits `[HANDOFF:...]` and `[COMPLETE:...]` signals. Planning skills (`/mission-control:mission`, `/mission-control:sortie`, `/mission-control:flight`, debriefs, `/mission-control:routine-maintenance`) produce artifacts only and never modify source files.

**Spawned agents** (Developer, Reviewer, Architect, Executor, Validator) do not have the Skill tool. Everything they need is in `.flightops/`; they must not try to load plugin skills.

**Methodology drift.** A SessionStart notice from the plugin means this project is behind the installed plugin version. Recommend `/mission-control:preflight-check` or `/mission-control:init-project` to bring it current; never apply migrations by hand.
```

### 8. Post-Sync Instructions

If this run changed `CLAUDE.md`, tell the user to restart Claude Code in this project; it is loaded at session start. Changes under `.flightops/` alone need no restart, because skills read those files when they need them; re-read any changed file you already have in context.
