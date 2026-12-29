---
name: agentic-workflow
description: Active orchestrator for multi-agent flight execution. Drives leg design and implementation leg by leg, reviews the work independently, and lands the flight as a pull request, pacing reviews and commits to get the most done per iteration.
---

# Agentic Workflow

Orchestrate multi-agent flight execution. You drive the full leg cycle — designing legs, spawning Developer and Reviewer agents, and managing git workflow — for the project's flight. Leg design review is risk-tiered (high-risk legs get a per-leg design review; low-risk legs go straight to implementation).

## Pacing

Get as much done per iteration as you can. Commits, reviews, and full test runs are yours to time: use one when it earns its cost, such as a checkpoint before risky work or an early review of a leg that others build on. Do not run them after each leg by habit; for many flights, one review and one commit at the end is enough.

Whatever the pacing:

- Before the PR is marked ready for review, every change has been independently reviewed and the full suite passes on the final code.
- A leg becomes `completed` only once its changes pass review. Committing it earlier does not change its status.
- Only you commit, and only landed work: never files a running Developer is still editing.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist)
- A mission must exist and be `active` — or the flight is a sortie (a standalone flight with no parent mission, planned via `/mission-control:sortie`)
- A flight must exist and be `ready` or `in-flight`

## Invocation

```
/mission-control:agentic-workflow flight {number} mission {number}
/mission-control:agentic-workflow sortie {number}
```

Examples: `/mission-control:agentic-workflow flight 03 mission 04`, `/mission-control:agentic-workflow sortie 07`

A sortie runs exactly as any other flight. The only differences are where its outcome comes from (its charter, not a mission) and that there is no mission artifact to update at landing.

## Phase 1: Context Loading

1. **Read `.flightops/ARTIFACTS.md`** for how this project handles each artifact — storage location, format, and any actions the project defines at create and transition time (e.g., transitioning a ticket, posting a notification). Honor these when you or a spawned agent moves an artifact through its lifecycle.
2. **Read `.flightops/agent-crews/leg-execution.md`** for project crew definitions, interaction protocol, and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/leg-execution.md`)
   - **Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections. Each prompt subsection MUST have a fenced code block.
   - **If the file exists but is malformed**: STOP. Tell the user: "Phase file `leg-execution.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults." Do NOT improvise missing prompts — halt and get the file fixed.
3. **Read the mission artifact** — outcomes, success criteria, constraints. For a sortie, read its charter instead, which carries the same three things
4. **Read the flight artifact** — objective, design decisions, leg list
5. **Read the flight log** — ground truth from prior execution
6. **Count total legs** from the flight spec — track progress throughout
7. **Determine starting point** — which leg is next based on flight log and leg statuses

**Mark flight as in-flight**: After loading the flight artifact, if the flight status is `ready`, update it to `in-flight` before proceeding, performing any transition-time handling `.flightops/ARTIFACTS.md` defines for that transition (default: none). If already `in-flight`, leave it as-is.

If resuming a flight already in progress, verify state consistency:
- Flight log entries must match leg statuses
- If discrepancies exist, remediate before proceeding

## Phase 2: Leg Cycle

Repeat for each leg in the flight.

**Out-of-scope defects found mid-flight**: when you or a Developer finds something broken that this flight isn't chartered to fix, do not fold it into the leg in hand — that is how flights lose their shape. Log it as a squawk via the `/mission-control:squawk` skill and defer it, noting the id in the flight log. Two exceptions: a `grounding` defect sitting directly in this flight's path is completed before the flight continues; and anything that fails the squawk qualification gate (needs design, changes a shared interface or schema) is raised to the operator as a possible new flight or sortie instead.

**Mid-execution scope changes**: if the work in this flight stops serving its original purpose (operator pivots, prior assumptions invalidated), don't rewrite the mission/flight artifacts in place. Preserve the original framing as commentary, record the pivot decision in the flight-log Flight Director Notes with rationale, and treat the new framing as the live spec going forward. If the pivot supersedes content in an upstream artifact (maintenance report, prior debrief), annotate at the artifact header rather than rewriting the body — inspection records are snapshots, not living plans. If the flight is a sortie and the discovered work is a second, independent cluster of decisions, the sortie does not grow to hold it: land or abort with what the charter covers, and raise the rest to the operator as a new sortie or mission (see the Escalate verb in `/mission-control:sortie`).

### 2a: Leg Design

1. **Design the leg** — the Flight Director does this directly (artifact only, never code):
   - **Work from actual outcomes.** Use the Developers' reports and what you have already read; go back to the flight log only for something you are missing. Note environment constraints (container vs host, user context, required env vars).
   - **Read the code the leg will touch**, as far as the scope and the risk checks below need. The Developer reads it again to implement.
   - **Run the risk checks** (each of these has bitten a past flight):
     - *Schema changes*: migration creation AND execution belong in the same leg — a schema defined but never migrated is a gap.
     - *Reachability*: for every state, lifecycle value, or condition an acceptance criterion depends on, verify no lower layer forecloses it — FK `ON DELETE` behaviors, constraints, caches, fallback handlers that silently mask the state, platform or configuration limits (a window minimum, a size cap, a feature flag, a permission tier) that make the condition impossible to reach. Tests that pin behavior the new design breaks must be inverted or renamed in this leg (rename over delete-and-readd, so git blame documents the intent shift).
     - *Cache freshness*: for every cache the leg reads or populates, declare its source of truth, exactly one rebuild trigger, and the maximum staleness acceptable to the user — then confirm every user action that mutates the source invalidates the cache. A cache that "works fine" is not the same as one that reflects current config.
     - *Interface changes*: grep for consumers of any changed symbol; if tests or out-of-scope source call it, decide explicitly whether updating them is part of this leg.
   - **Write the leg artifact** and persist it per `.flightops/ARTIFACTS.md`, including any create-time handling the project defines. It needs: an objective stating exactly what the leg accomplishes; acceptance criteria that are binary, observable, and complete (a criterion only verifiable against the running system references a behavior-test slug instead — see Behavior Tests below); and verification steps saying exactly how to confirm each criterion.
   - **Keep it short.** The Developer reads the code itself, so spend implementation guidance only on constraints, ordering, or edge cases it could not see there, and leave out restated flight context.
   - **Cite code durably.** Prefer `file:symbol` or `file:line — "snippet"` over bare line numbers. Recheck citations only if the code changed after you wrote them (a leg drafted ahead or resumed later); if cited content has vanished, flag it for the human — the gap may be fixed, or the leg obsolete.
   - **Size for decisions and risk, not effort.** A leg is a coherent feature slice carrying its own tests and doc updates. Split only where a mid-leg human decision or a hard-to-reverse step needs its own checkpoint — never by task type (standalone tests-only or docs-only legs are a smell).
   - **Legs are immutable once `in-flight`.** If requirements change mid-implementation, mark the leg `aborted` (changes rolled back) and create a new one.
2. **Risk-tier the leg — out loud.** Record the call and its rationale in the flight log's Flight Director Notes.
   - **High-risk** — any of: schema or migration changes; shared-interface changes with existing consumers; state-machine or lifecycle changes; cache/freshness behavior; security-sensitive surface; or the leg reverses/contradicts something in the flight spec or a prior leg's outcome → run the design review (step 3)
   - **Low-risk** — additive, single-surface work within established codebase patterns → skip step 3; code review still covers the result
   - When in doubt, tier high — the review is cheap relative to a wrong leg
3. **Have the implementing Developer review the design first** (high-risk legs only). This is one agent, not two: send it the "Review Leg Design" prompt and tell it to return its findings (all severities, or none) before it sets the leg `in-flight` or edits anything.
   - Fix high-severity issues, fix medium ones unless there is a clear reason not to, and apply the rest at discretion. Then continue the same Developer to implement (2b)
   - If you changed the design substantively, have it check the changes first. **Max 2 rounds** — if high-severity issues remain, escalate to the human
4. **Update leg status** to `ready`

### 2b: Leg Implementation

**NEVER implement code directly.** Spawn a Developer agent via the Task tool.

**Interactive/HAT legs**: If the leg is a HAT (human acceptance test), alignment, or other interactive leg (identified by slug like `hat-*`, `alignment-*`, or explicit marking in the flight spec), do NOT spawn agents to execute it autonomously. The human performs verification — the Flight Director guides them through it:
1. **Design the leg** normally (2a), but keep it lightweight — the acceptance criteria are verification steps, not implementation tasks
2. **Skip the autonomous implementation cycle** (no Developer/Reviewer agents)
3. **Guide the human through verification in short batches** — group the steps that use the same screen or setup into one checklist and ask only for what failed or looked wrong. Present a step alone when later steps depend on its result
4. **Fix issues inline** — if the human reports a failure, diagnose and fix it (spawning a Developer agent if code changes are needed), then re-verify that step before moving on
   - **Fix-vs-feature gate**: an operator request arising mid-HAT that adds new behavior (a FEATURE) is promoted to a scoped design review before implementation; only look-and-feel FIXES ride the inline protocol. The fix-vs-feature line is the Flight Director's call, made out loud.
   - **Multi-surface scope trigger**: if even a look-and-feel fix spans more than one page or surface, have the Developer making it do the design check first (2a step 3). These fixes routinely carry riders, such as unguarded inputs and cross-file wiring
5. **Close out when all steps pass** — update artifacts (including the flight-level updates in 2d if this is the last leg), then commit whatever is outstanding and push. Code changed by fixes here must meet the Pacing conditions too. If a draft PR is open and no interactive leg remains, mark it ready for review

**Standard (autonomous) legs**: Spawn a Developer agent. Whether to review or commit before the next leg is your call (see Pacing).

1. **Hand the leg to a Developer** with the "Implement" prompt from the leg-execution phase file
   - Continue the previous leg's Developer with `SendMessage` when it is available: it already knows the project, the flight, and the code so far. Send the new leg, what changed, and the standing instructions below: include them in every hand-off, whether a spawn or a continuation, because a long-running agent can lose earlier ones
   - Spawn a new one (`subagent_type: "general-purpose"`) for the first leg, when `SendMessage` is unavailable, when the last Developer failed or its leg was aborted, or when the next leg is in an unrelated part of the codebase
   - The Developer updates leg status to `in-flight`, implements to acceptance criteria, then sets it `landed`, updates the flight log including every file it touched, and signals `[LAND:leg]` — it does not commit
   - Tell the Developer to run only the tests that cover what it changed; you run the full suite
   - State that these completion steps override any completion checklist carried in the leg file itself — legs planned under an older protocol may tell it to commit, mark the leg `completed`, or signal `[COMPLETE:leg]`
   - Instruct the Developer that whenever it changes the leg's status, it must also perform any transition-time handling the project's `.flightops/ARTIFACTS.md` defines for that transition (default: none). State this directly — don't assume the crew file carries it.

### 2c: Leg Transition

**Design ahead.** Developers run in the background, so draft the next leg (2a) while the current one is being implemented. Hold flight-log writes until the current leg lands, and leave the draft in `planning`. Stay one leg ahead at most, and wait if the next leg's shape depends on how this one turns out.

On `[LAND:leg]`, correct the draft against what the Developer actually did (deviations, moved or renamed code), set it `ready`, and hand it over. After the last autonomous leg, go to Phase 2d.

### 2d: Flight Review and Landing

After all autonomous legs are implemented. An earlier review follows steps 1 and 2 the same way, for the legs it covers:

1. **Start the review and the full test suite together.** Run the suite yourself in the background, with a timeout, while a Reviewer agent (`subagent_type: "general-purpose"`) works. Wait for both results before going on
   - Provide the "Review" prompt from the leg-execution phase file's Prompts section, and say that you are running the suite so it need not
   - The Reviewer evaluates the flight branch against its base — committed or not, new files included — for acceptance criteria, code quality, and whether CLAUDE.md, README, and other docs reflect any new commands, endpoints, configuration, or APIs. For work an earlier review confirmed, it only needs to check how later changes affect it
   - In addition to the crew prompt, instruct the Reviewer that new classical-only public-key cryptography (RSA, DH, ECDH/ECDSA/EdDSA) is a blocking issue unless the flight records a design decision for it — post-quantum (ML-KEM or hybrid for key exchange, ML-DSA/SLH-DSA for signatures) is the standard
   - Also tell the Reviewer that redundant tests are a finding: CI time is a cost
   - The Reviewer signals `[HANDOFF:confirmed]` or lists issues with severity
2. **If there are blocking issues or test failures**, send them to the flight's last Developer with the "Fix Review Issues" prompt, then send the same Reviewer the fix diff to re-check
   - Continue both with `SendMessage`; spawn new agents only if it is unavailable. Never give the Reviewer the Developer's reasoning
   - Non-blocking issues alone do not start another round: fix them in the same pass or record them in the flight log
   - Re-run the full suite once after the last fix. **Max 3 cycles**, then escalate to the human
3. **Close out the artifacts** before the final commit: set every finished leg to `completed`, set the flight to `landed`, and check the flight off in the mission artifact (sorties have none — skip). If a HAT or other interactive leg is still to come, leave the flight `in-flight` and do the flight-level updates when that leg closes out. Perform any transition-time handling `.flightops/ARTIFACTS.md` defines for each (default: none)
4. **Commit** all outstanding code and artifacts yourself, once the suite has passed and the review is confirmed — no agent is needed for this
5. **Open the PR**, ready for review (as a draft only while an interactive leg remains), with the leg checklist in the body (see PR Body Format below)

## Phase 3: Flight Completion

1. **Signal `[COMPLETE:flight]`**
2. **Hand off to the operator** — The PR is ready for review. Recommend `/mission-control:flight-debrief` next, on the flight branch before merging, so the debrief joins this PR; merging first is the operator's call.

The debrief transitions the flight to `completed`.

## Behavior Tests as Acceptance Verification

A flight or leg may use a **behavior test** spec for acceptance criteria that unit and integration tests cannot cover (UI flows, multi-component interactions, AI agent behavior). Author specs inline during planning, following `${SKILL_DIR}/../behavior-test/AUTHORING.md`.

- A leg references the test by slug, e.g. "Acceptance: `/mission-control:behavior-test discord-engagement` passes."
- Run it yourself by invoking the skill, not through a Developer — it orchestrates its own crew.
- The leg's flight-log entry references the run log.
- A failing behavior test is an unmet acceptance criterion: **the leg does not land while the test fails.** Investigate, fix, re-run. If the operator instead accepts the failure as a known issue, the leg may land with that disposition recorded in the flight-log entry alongside the run-log path — the flight debrief carries it forward.

## Architecture

The Flight Director (you) orchestrates according to this skill. Project crew composition, roles, models, and prompts are defined in `.flightops/agent-crews/leg-execution.md`. Where an older crew file's protocol disagrees with this skill (fresh agents for every leg, a separate commit agent), this skill wins.

**Separation is mandatory.** Project crew agents run in the project and load its CLAUDE.md and conventions. The Reviewer has no knowledge of the Developer's reasoning — only the resulting changes. This provides objective review.

**Model selection:** Spawn each crew agent with the model the phase file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the phase file assigns the role no model. MC may use Opus for complex planning. Never use Opus for the Reviewer.

## Handoff Signals

Signals are part of the Flight Control methodology and are NOT configurable per-project. All crew agents must use these exact signals:

| Signal | Emitted By | Meaning |
|--------|-----------|---------|
| `[HANDOFF:review-needed]` | Developer | Code/artifact ready for review |
| `[HANDOFF:confirmed]` | Reviewer | Review passed |
| `[BLOCKED:reason]` | Any crew agent | Cannot proceed, needs resolution |
| `[BLOCKED:exceeds-squawk-scope]` | Developer | A squawk fix needs design work — revert and escalate (see `/mission-control:squawk`) |
| `[LAND:leg]` | Developer | Leg implemented and `landed`; flight log updated; committing is left to the Flight Director |
| `[COMPLETE:squawk]` | Flight Director | Squawk(s) implemented, reviewed, and committed (see `/mission-control:squawk`) |
| `[COMPLETE:flight]` | Flight Director | Flight landed |

## Flight Director Decision Log

Under `### Flight Director Notes` in the flight log, record only decisions a later reader could not infer from the artifacts: risk-tier calls, scope and pivot calls, fix-vs-feature calls, escalations, review rounds beyond the first and design-check blocks (with cause). One line each, with the reason. Do not log spawns, signals, or files loaded.

## Git Workflow

All agents work in the project root on a feature branch created at flight start. Branch naming and commit message format follow the project's **Git Conventions** in `.flightops/ARTIFACTS.md` — create the flight branch per that scheme at flight start (for a sortie, the sortie branch scheme).

**PR body format:**

```markdown
## {Flight Title}

{Flight objective — one paragraph}

**Mission**: {Mission Title}  *(for a sortie: **Sortie**: standalone — {charter outcome sentence})*

## Legs

- [x] `{leg-slug}` — {brief description}
- [x] `{leg-slug}` — {brief description}
```

## Rolling Back

When a leg fails or is aborted, undo only that leg's changes: revert its commits if it has its own, otherwise work from the files its Developer listed. Other legs may sit uncommitted in the same working tree, so never reset or check out the whole tree. Escalate to the human with what happened.
