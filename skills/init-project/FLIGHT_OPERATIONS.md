# Flight Operations Quick Reference

> For full methodology docs, see [mission-control](https://github.com/msieurthenardier/mission-control)

## Before You Start

**Read these files in order:**
1. `.flightops/ARTIFACTS.md` — Where and how artifacts are stored (project-specific)
2. The **flight log** for your active flight — Ground truth for what happened
3. The **leg artifact** you're implementing — Your acceptance criteria

---

## Roles

- **Flight Director** — the interactive session in the project, the one the human talks to. It runs every `/mission-control:*` skill, plans directly, and spawns and directs the crew. It never edits source code itself.
- **Crew** — agents the Flight Director spawns (Developer, Reviewer, Architect, and others per `.flightops/agent-crews/`). Each does its job and reports back. A crew agent is never the Flight Director.

---

## The Hierarchy

| Level | Audience | What it is | Sizing |
|-------|----------|------------|--------|
| **Mission** | Humans | One meaningful outcome, stated in human terms | Typically 1-3 flights |
| **Flight** | Humans + AI | A technical spec with pre/in/post-flight checklists | One coherent cluster of design decisions and risks |
| **Leg** | AI agents | A coherent feature slice with explicit, binary acceptance criteria | Boundaries sit at decision and risk points, not effort |

**Lifecycle states:**
- **Missions**: `planning` → `active` → `completed` (or `aborted`)
- **Flights**: `planning` → `ready` → `in-flight` → `landed` → `completed` (or `aborted`)
- **Legs**: `planning` → `ready` → `in-flight` → `landed` → `completed` (or `aborted`)
- **Sorties**: the flight lifecycle — a sortie is a flight with no parent mission, see below
- **Squawks**: `open` → `in-progress` → `completed` (or `deferred` / `escalated`) — outside the hierarchy, see below

**Phase gates require confirmation.** A mission must be fully agreed with the human before any flight is designed; a flight must be fully agreed before any leg is designed. For a sortie, the charter takes the mission's place and must be agreed before the flight is designed. Never skip ahead — get explicit confirmation at each transition. Squawks sit outside these gates by design; their equivalent control is the qualification gate in the Squawks section.

---

## Crew

Crew files in `.flightops/agent-crews/` define each phase's roles, models, and prompts. Legs and squawks, however small, are implemented by a spawned Developer and reviewed by a separate Reviewer that sees only the resulting changes, never the Developer's reasoning. The Flight Director never implements.

---

## Workflow Signals

Emit at the end of your response, on its own line:

| Signal | When |
|--------|------|
| `[HANDOFF:review-needed]` | Artifact changes ready for validation |
| `[HANDOFF:confirmed]` | Review complete, no issues |
| `[BLOCKED:reason]` | Cannot proceed |
| `[BLOCKED:exceeds-squawk-scope]` | A squawk fix turned out to need design work — stop, revert, escalate |
| `[LAND:leg]` | Leg implemented, verified, logged, and `landed`; committing is left to the Flight Director |
| `[COMPLETE:squawk]` | Squawk(s) implemented, reviewed, and committed |

---

## Implementing a Leg

1. Read the leg artifact and the flight log; consult the flight for the design decisions the leg cites. Set the leg to `in-flight`.
2. Implement to the acceptance criteria, updating project docs the change affects. Work through small mismatches between the leg and the code and log them; signal `[BLOCKED:reason]` only if the leg cannot be built as written.
3. Run the tests that cover your change, with the runner's timeout flag so a hang fails fast. Fix the cause of any hang and note it in the flight log.
4. When every criterion is verified and tests pass, add the leg's flight-log entry (what changed, how it was verified, any decision, deviation, or anomaly), set the leg to `landed`, and signal `[LAND:leg]`. Do not commit.

Locations and formats are in `.flightops/ARTIFACTS.md`.

---

## Sorties — One Flight, No Mission

A **sortie** is a flight with no parent mission, for one self-contained outcome with one cluster of design decisions. A short **charter** (outcome, why now, success criteria, constraints) stands in for the mission; everything else runs as a flight. Plan with `/mission-control:sortie`, execute with `/mission-control:agentic-workflow sortie {NN}`, debrief with `/mission-control:flight-debrief sortie {NN}`. **A sortie never grows in place**: a second, independent decision cluster escalates it to a mission, or once in flight becomes a new sortie or mission.

---

## Squawks — Small Fixes Outside the Hierarchy

Not every fix deserves a mission. A **squawk** is a standalone artifact for work too small to plan: one defect, or one routine servicing update. It has no parent mission, no flight, no leg, and no debrief. Logged and completed via `/mission-control:squawk`; stored per `ARTIFACTS.md` (default `squawks/{id}-{slug}.md`).

**It's a squawk only if all four hold:**

1. One coherent item — a single defect or a single routine update
2. No design decisions — the approach is obvious, or found in one read pass
3. Bounded blast radius — no shared-interface, schema/migration, lifecycle, or security-sensitive changes
4. Verifiable by an existing test, or one new one

Fail any one, and it's a sortie, a flight, or a mission. **This gate is the whole point** — a squawk that starts growing is marked `escalated` and handed to `/mission-control:sortie`, `/mission-control:flight`, or `/mission-control:mission`, never quietly expanded. If you are implementing a squawk and the fix spreads beyond the reported surface, stop, revert, and emit `[BLOCKED:exceeds-squawk-scope]`.

**Found a defect outside the current flight's scope?** Do not fold it into the leg. Report it so the Flight Director can log it as a squawk. Every completed squawk still gets an independent Reviewer, batched across the turnaround.

---

## Service Reports — Feedback to the Methodology

A **service report** sends a recurring defect in the *methodology* upstream to the mission-control plugin. Only the operator starts one, with `/mission-control:service-report`; no skill or crew agent triggers it, and nothing is sent without the operator approving the exact text. Debriefs just record methodology observations.

---

## Just-in-Time Planning

Flights and legs are created one at a time, not upfront. Those listed in a parent artifact are tentative, so a missing flight or leg artifact is not a defect.

---

## Flight Review and Commit

The Flight Director decides when to review and commit, aiming to get the most done per iteration; for many flights, once at the end is enough. Squawks are reviewed and committed once per turnaround. Before a flight's PR is ready for review:

1. A Reviewer has evaluated every change on the flight branch, committed or not, against the legs' acceptance criteria, and the full test suite passes on the final code. Blocking issues are fixed and re-reviewed until `[HANDOFF:confirmed]`; non-blocking issues are fixed if straightforward, otherwise noted in the flight log.
2. The artifacts are up to date before the final commit: legs `completed` with criteria checked off, legs checked off in the flight, flight `landed` with a flight-log entry, flight checked off in the mission (a sortie has none), and project docs current.
3. All code and artifacts are committed per the Git Conventions in `ARTIFACTS.md`. The Flight Director then opens the PR and signals `[COMPLETE:flight]`.

`/mission-control:flight-debrief` later moves the flight from `landed` to `completed`.

---

## Database Schema Changes

When a flight modifies database schemas:

1. **Include migration steps in the leg** — schema changes need explicit CREATE/ALTER statements or migration commands
2. **Verify migrations run** — acceptance criteria must include confirming the migration executed successfully against the live database
3. **Update SCHEMA docs** — if the project maintains a SCHEMA reference, update it in the same leg that creates the migration
4. **Test against real DB** — unit tests with mocks are not sufficient for schema changes; verify against the actual database

A table defined in SCHEMA but never created via migration is a gap — treat schema documentation and migration execution as a single atomic operation.

---

## Behavior Tests

A behavior test verifies real-environment behavior (UI, live API, multi-component flows) that unit and integration tests cannot. A leg may name one as an acceptance criterion. The Flight Director runs it with `/mission-control:behavior-test <slug>`; a Developer or Reviewer never runs it. Spec and run-log formats and locations are in `ARTIFACTS.md`; evidence stays outside the project tree and is never committed.

---

## Key Principles

1. **Never modify in-flight legs** — Create new ones instead
2. **Artifacts are the record** — Issues, debt, design gaps, and lessons go in flight logs, debriefs, and mission known-issues, never in Claude Code memory
3. **Never leak operator identity** — No machine usernames or absolute home paths in artifacts, code, tests, or commit messages; use repo-relative paths or `<username>` placeholders
