---
name: squawk
description: Log and complete squawks — small, standalone defects and routine servicing updates that don't warrant a mission. Use for bug fixes, dependency bumps, config corrections, and doc fixes. Also the holding pen for out-of-scope defects found mid-flight.
---

# Squawk

In aviation, a **squawk** is a discrepancy logged in the aircraft's logbook. A mechanic clears it with a recorded corrective action, signed off by someone other than the person who reported it. Small squawks are handled on the turnaround; anything bigger sends the aircraft to the hangar.

A squawk is Flight Control's unit for work too small to be a mission. It is **not** part of the mission → flight → leg hierarchy — it stands beside it, with no parent and no debrief.

## When to Use

**Log a squawk** when work meets **all four** of these:

1. **One coherent item** — a single defect or a single routine update
2. **No design decisions** — the fix approach is obvious, or discoverable in one read pass
3. **Bounded blast radius** — no shared-interface changes, no schema/migration changes, no lifecycle or state-machine changes, no security-sensitive surface
4. **Verifiable** — an existing test covers it, or one new test does

If any one of these fails, it is not a squawk. Recommend `/mission-control:sortie` (one self-contained outcome with one cluster of design decisions), `/mission-control:flight` (new work under an active mission), or `/mission-control:mission` (a larger outcome) instead, and say which criterion it failed.

**Types:**

| Type | Meaning | Examples |
|------|---------|----------|
| `defect` | Something is broken | Null check, off-by-one, wrong error message, broken link, failing edge case |
| `servicing` | Routine upkeep, nothing broken | Dependency bump, lint rule, config correction, doc fix, log-level change |

**Severity:**

| Severity | Meaning |
|----------|---------|
| `grounding` | Must be completed before further work in the affected area |
| `routine` | Can be carried; picked up at the next convenient turnaround |

**Status**: `open` → `in-progress` → `completed`, or `deferred` / `escalated`.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist with a Squawk section — run `/mission-control:init-project` to apply migration 006 if missing)

## Invocation

```
/mission-control:squawk {description}                      Log a new squawk
/mission-control:squawk list                               List open, in-progress, and deferred squawks
/mission-control:squawk complete {id} [{id} ...]         Complete one squawk or a batch
/mission-control:squawk defer {id}                        Carry a squawk forward with a reason
/mission-control:squawk escalate {id}                     Promote to a sortie, flight, or mission
```

## Context Loading (all verbs)

1. **Read `.flightops/ARTIFACTS.md`** for how this project handles the squawk artifact — its storage location, format, naming/sequence conventions, Git Conventions, and any actions the project defines at create and transition time (e.g. opening a ticket, posting a notification). Honor these whenever you or a spawned agent creates a squawk or moves one through its lifecycle.
   - **If ARTIFACTS.md has no squawk conventions**: STOP and tell the user to run `/mission-control:init-project` to apply migration 006.
2. **Read `.flightops/agent-crews/leg-execution.md`** for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/leg-execution.md`). Squawks reuse the leg-execution crew — Developer and Reviewer — rather than defining their own.
   - **If the file exists but is malformed** (missing `## Crew`, `## Interaction Protocol`, or `## Prompts` with fenced code blocks): STOP and tell the user to fix it or re-run `/mission-control:init-project`. Do not improvise missing prompts.
   - **Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

## Verb: Log

1. **Qualify it.** Check the four criteria above out loud. If it fails one, say which, recommend `/mission-control:sortie`, `/mission-control:flight`, or `/mission-control:mission`, and stop — do not log a squawk as a workaround for scope.
2. **Gather evidence yourself.** Read the relevant code, run the failing command, check the current dependency version. Cite durably — prefer `file:symbol` or `file:line — "snippet"` over bare line numbers. Keep it to a few lines; a squawk is not an investigation report.
3. **Ask only for what is still missing**, in one message: how to reproduce a `defect`, why a `servicing` update is needed now. Propose the severity yourself and let the user correct it. If nothing is missing, ask nothing.
4. **Assign the next sequence number** by scanning existing squawks at the location ARTIFACTS.md defines, following the project's naming conventions.
5. **Write the artifact** with status `open`, persisted per ARTIFACTS.md, then perform any create-time handling the project defines for it.
6. **Offer to complete it now** if severity is `grounding`, or if the user is not mid-flight. Otherwise leave it open.

## Verb: List

Scan squawks at the location ARTIFACTS.md defines and report those not in a terminal state (`completed`, `escalated`), grouped by severity with `grounding` first. For each: id, title, type, status, age in days.

Flag squawks that have gone stale: `grounding` open more than 7 days, `routine` open more than 30 days. A squawk log that rots is worse than no log — call it out.

## Verb: Complete

Completion is where the Developer/Reviewer separation applies. **Never implement directly** — spawn agents.

Multiple squawks may be completed in one pass. That batching is the point: one branch, one review, one commit for several small items, the way a mechanic clears several open logbook items on a single visit.

### 1. Confirm the batch

Read each named squawk and drop any already `completed` or `escalated`, saying so. The operator named the ids, so start without asking again.

### 2. Create the branch

Per the project's Git Conventions in ARTIFACTS.md, using the squawk branch scheme (single vs. batch).

### 3. Spawn one Developer for the batch

Spawn one Developer (Task tool, `subagent_type: "general-purpose"`, working directory: the project root) with the "Implement" prompt from the leg-execution crew file, adapted to the batch. Never run concurrent Developers: they would share one working tree. In your spawn prompt, state directly — do not assume the crew file carries it:

- Every squawk's report, evidence, and severity
- That it works through them one at a time, moving each to `in-progress` as it starts and performing any transition-time handling the project's ARTIFACTS.md defines for that transition (default: none)
- That it runs each squawk's own check as it goes, and the project's test suite once at the end of the batch
- That it must record the **corrective action** and **verification** in each squawk artifact, including the files it touched, so one squawk can be backed out alone
- That it must **NOT commit** — the Flight Director commits after review
- **The scope gate**, applied to each squawk separately: if a fix turns out to require design decisions, touch shared interfaces or schemas, or spread beyond the reported surface, it must stop that squawk, revert only that squawk's changes, report `[BLOCKED:exceeds-squawk-scope]` with the squawk id and an explanation, and carry on with the rest

### 4. Handle scope breaches

On `[BLOCKED:exceeds-squawk-scope]`: verify the working tree is clean of that squawk's changes, mark it `escalated` (see the Escalate verb), drop it from the batch, and continue with the rest. Report it to the user at the end — do not silently expand a squawk into real work.

### 5. Spawn one Reviewer for the whole batch

Spawn a Reviewer (Task tool, `subagent_type: "general-purpose"`, working directory: the project root) with the "Review" prompt from the leg-execution crew file. In your spawn prompt, state directly:

- Each squawk's report and its recorded corrective action
- That the review is **scoped to the diff** — verify each squawk's corrective action is correct, complete, tested, and confined to the reported surface. Do not open adjacent quality questions; anything worth fixing beyond the diff gets logged as a new squawk, not folded into this one.
- That it signals `[HANDOFF:confirmed]`, or lists issues with severity and `file:line` references

The Reviewer has no knowledge of any Developer's reasoning — only the resulting changes. That separation is the sign-off, and it is not optional, however small the fix.

### 6. Fix loop

On blocking issues, send them all at once to a Developer with the "Fix Review Issues" prompt, then have the same Reviewer check only the fixes (resume it if possible, otherwise spawn one with its earlier findings). Non-blocking issues do not trigger another cycle: fix them alongside blocking ones or note them as accepted. **Max 3 cycles** — escalate to the human if blocking issues persist.

### 7. Commit and close out

After the Reviewer confirms:

1. Update each squawk artifact: status `completed`, completion date, sign-off (reviewer verdict), and the branch name as the commit reference (a commit cannot contain its own sha; do not amend or add a commit for it) — performing any transition-time handling ARTIFACTS.md defines
2. Commit code and squawk artifacts together, per the project's Git Conventions squawk commit scheme
3. Open a PR, ready for review — not draft. A squawk has no multi-leg progression to track.
4. Signal `[COMPLETE:squawk]`

## Verb: Defer

Set status `deferred` and record the reason and a revisit trigger ("next time this module is touched", "after flight 04 lands", "when the upstream fix ships"). A deferral without a trigger is just an open squawk with extra steps — insist on one.

Deferred squawks are carried, not forgotten: they surface in `/mission-control:squawk list` and as input to `/mission-control:routine-maintenance`.

## Verb: Escalate

When a squawk turns out to exceed its scope:

1. Set status `escalated` and record which of the four criteria it failed and what was discovered
2. Confirm no partial changes remain in the working tree
3. Recommend the right vehicle — `/mission-control:flight` if an active mission covers it; `/mission-control:sortie` if it is one self-contained outcome with one cluster of design decisions (the usual case for a squawk that turned out to need a design call or touch an interface); `/mission-control:mission` if it is bigger than that
4. Once the sortie, flight, or mission exists, link it from the squawk

The escalation gate is what keeps this path from becoming a bypass for real work. Aviation has the same rule: open the panel, find something bigger, and the aircraft goes to the hangar.

## Guidelines

### One Squawk, One Item

Resist bundling. Two unrelated defects are two squawks, even if you complete them in the same batch. The batch is an execution convenience; the artifact is the record, and a merged record can't be individually deferred, escalated, or reverted.

### Squawks Are Not a Backlog

This is a defect log, not a feature tracker. Anything that adds behavior a user would notice as new is a sortie, a flight, or a mission, no matter how small it looks. If the answer to "is this broken?" is no and the answer to "is this upkeep?" is also no, it does not belong here.

## Output

Deliverable: the squawk artifact(s), persisted per the conventions ARTIFACTS.md defines.

- **Log**: report the squawk id, type, severity, and whether it was left open or completed immediately
- **Complete**: report which squawks were completed, which escalated, the review outcome, and the commit/PR
- **List**: the grouped list plus any staleness flags
