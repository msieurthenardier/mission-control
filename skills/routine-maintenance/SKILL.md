---
name: routine-maintenance
description: Between-mission codebase health assessment. Run after `/mission-control:mission-debrief`, or after several sorties in a project with no mission in between — never after an individual flight or sortie — to verify the codebase is flight-ready or scaffold a maintenance mission. Per-flight findings instead roll into the next flight, get logged as squawks via `/mission-control:squawk`, or accumulate into an end-of-mission maintenance flight — not into this skill.
---

# Routine Maintenance

Perform an exhaustive, aviation-style codebase inspection after a mission completes — not after individual flights. In a project running sorties (standalone flights, via `/mission-control:sortie`) with no mission in between, the equivalent boundary is several completed sorties; `/mission-control:flight-debrief` recommends it once three have accumulated since the last inspection. Produces a findings report and optionally scaffolds a maintenance mission for significant issues.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist)

## Workflow

### Phase 1: Context Loading

Read `.flightops/ARTIFACTS.md` first; it defines where each artifact lives, its format, and any create or transition actions. **If it is missing**, STOP and tell the user to run `/mission-control:init-project`.

Then load the rest in one parallel batch:

- **Prior maintenance reports**: findings deferred and never addressed by a maintenance mission.
- **Squawks** that are open, in-progress, or deferred. A long tail of stale deferrals is itself a finding.
- **The most recently completed mission**, its debrief, and its flight debriefs.
- **Sorties completed since the last maintenance report**, and their flight debriefs; a sortie has no mission debrief, so this is the only record of the debt it left. When sorties are the whole trigger, they replace the mission context.
- **Project stack and shape**: `README.md`, `CLAUDE.md` (at the root or in `.claude/`), package files, module boundaries, and a rough source file count.

Everything carried over from these is **known debt**: report a matching finding as "previously identified in {source}", not as a new discovery.

### Phase 2: Scoping Interview

Categories 1–7 always apply. Decide the rest from the repository instead of asking:

- CI/CD pipelines → Category 8 + CI/CD Reviewer
- Deployments, databases, or environment-specific config → Category 9
- Monitoring, metrics, or observability tooling → Category 10
- User-facing UI → Accessibility Reviewer

Then send one message: state which of these you enabled, and ask where to focus (recent changes and since when, specific areas, or the full codebase) and whether there are particular concerns. If the user's request already answers this, state your reading and proceed.

### Phase 3: Delegation Planning

Pick the crew and go; do not stop for approval of the plan.

- **Recent changes**: scope is the files changed since the cutoff plus their immediate dependencies. One agent per role.
- **Specific areas**: scope is the areas the user named. One agent per role.
- **Full codebase, up to about 500 source files**: one agent per role, full project.
- **Full codebase, larger**: split the Inspector into one **tool-pass Inspector** (test suite, linters, type checker, audits; reads command output, not source) and **module Inspectors** (manual review, one per module or top-level source directory, combining small ones). Scope the Security Reviewer to security-critical paths such as auth, API handlers, and data access.

Spawn every agent in one parallel batch; none waits for another. If more are spawned than can run at once, Claude Code queues the rest.

### Phase 4: Specialist Review

Read `.flightops/agent-crews/routine-maintenance.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/routine-maintenance.md`).

**Validate structure**: The crew file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Crew file `routine-maintenance.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

Spawn all agents from Phase 3 in one message (Agent tool, `subagent_type: "general-purpose"`). Give each its prompt from the crew file, its scope, the project stack, known debt relevant to its role, and the user's areas of concern. Also instruct every agent directly:

- **Read-only.** It may run tests, linters, type checkers, and audits, but must never modify source files, configuration, or dependencies.
- **Concise findings.** Title, severity estimate, file path, and one line of evidence each; code excerpts only for the most serious; no raw command output.

**No double coverage.** The Security Reviewer owns Category 1; the Inspector contributes only an automated secret scan. When the CI/CD Reviewer is enabled, it owns Category 8 and the Inspector skips it.

Role-specific instructions to add:

- **Inspector**: pass along any test metrics from the debriefs you loaded (timing, failures, skips, flakes). Have it look for trends such as rising suite times, recurring flakes, and growing skip lists, and report concrete optimizations as Category 2 findings tied to that evidence.
- **Security Reviewer**: assess post-quantum readiness. Inventory the project's public-key cryptography (key exchange, signatures, certificates, TLS configuration, firmware or artifact signing — in code and dependencies), flag classical-only algorithms (RSA, DH, ECDH/ECDSA/EdDSA) against the post-quantum standard (ML-KEM or hybrid for key exchange, ML-DSA/SLH-DSA for signatures, AES-256, SHA-384+, TLS 1.3), and rate higher where data must stay secret for years, signatures must verify for years, or the crypto is hard to update after deployment. Note whether the stack offers a post-quantum option.

Merge and de-duplicate the results before Phase 5.

### Phase 5: Severity Assessment

Spawn one **Architect** agent with the crew file's "Assess Findings" prompt, all reviewer findings, and the known debt. Skip the spawn if the reviewers returned no findings.

Instruct it directly: where a finding looks wrong, overlapping, or under-evidenced, read the code and settle it, then return final severities. There is no roundtable; list anything it cannot settle under "Unresolved" with both readings, for the human to decide in Phase 6. This overrides an older project crew file that asks for roundtable challenges.

| Severity | Meaning |
|----------|---------|
| **Pass** | Inspected and healthy, or the finding was not real |
| **Advisory** | Genuine improvement, no urgency; deferring is acceptable |
| **Action Required** | Will compound or cause problems if left for another cycle |
| **Critical** | Causes failures, security vulnerabilities, or data loss; blocks further work |

The overall assessment is **Flight Ready** if everything is Pass or Advisory, otherwise **Maintenance Required**.

### Phase 6: Human Review and Scoping

Present everything in one message and wait once:

1. The overall assessment and a findings table grouped by severity, plus anything the Architect left unresolved.
2. **Squawks.** Findings that meet the `/mission-control:squawk` gate: one coherent item, no design decisions, bounded blast radius, verifiable by an existing test or one new one. Offer to log these instead of putting them in a mission, whatever the overall assessment.
3. **Mission scope**, only if Maintenance Required. Recommend every remaining Critical plus the top Action Required findings, about 5-7 items, sized to land in one focused session. Say how many findings are deferred; they stay in the report and resurface next cycle.

Ask the user to correct any severity, confirm the squawks, and confirm or edit the mission scope.

Log confirmed squawks via `/mission-control:squawk` in one pass, reusing the evidence already gathered rather than interviewing per item, and note each id beside its finding in the report. If only Advisory items were found, say "Flight Ready" and do not push for a mission.

### Phase 7: Generate Maintenance Report

Persist the maintenance report following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none). If a report already exists for the same date, disambiguate per the project's naming (e.g., append a numeric suffix).

Use the report format `.flightops/ARTIFACTS.md` defines. Also record the scope inspected. Give healthy categories one line and spend detail only on Action Required and Critical findings.

**Methodology corpus notice**: this skill runs between missions, which is the one place in Flight Control that sees mission boundaries accumulate. Count the mission debriefs in the project, counting each debriefed sortie as a mission too (a sweep treats it as one). If there are three or more and the project has no service report artifacts — or its newest one predates the last two missions — add one line to the report:

> "{N} missions of debriefs have accumulated and `/mission-control:service-report` has not been run against them. It sweeps flight and mission debriefs for methodology friction that turned out to be a recurring trend, and files it upstream. Operator-invoked; nothing runs it for you."

**Recommend only — never invoke it, and never offer to.** The reporting skill is deliberately triggered by nothing; a handoff from here would reintroduce the cadence it exists to avoid. Skip the line entirely if the project's `ARTIFACTS.md` has upstream reporting disabled.

**Regression-gate recommendations**: when a finding identifies a behavior worth pinning against future regression (especially one that requires real-environment observation — UI flow, multi-component interaction, AI agent behavior), recommend authoring a **behavior test** spec for it. The next planning conversation (or the scaffolded maintenance mission's flight design) writes the spec inline. See `${SKILL_DIR}/../behavior-test/AUTHORING.md` for when behavior tests fit and how to author one.

### Phase 8: Scaffold Maintenance Mission (conditional)

**Only if**: Overall assessment is Maintenance Required AND the user confirmed they want a maintenance mission. Only the findings the user selected in Phase 6 are scaffolded — deferred findings remain in the report for future cycles.

This phase produces the mission and its flights, ready for `/mission-control:agentic-workflow` to design and execute the legs. It does not scaffold legs and does not run `/mission-control:mission` or `/mission-control:flight` separately.

#### 8a. Mission

Scan existing missions (at the location `.flightops/ARTIFACTS.md` defines) to determine the next sequence number per the project's naming conventions. Create the maintenance mission (slug `{NN}-maintenance`) following the mission conventions in `.flightops/ARTIFACTS.md`:
- **Status**: `planning`
- **Outcome**: "Resolve codebase health issues identified in maintenance report {YYYY-MM-DD}"
- **Context**: Link to the maintenance report created in Phase 7 (at its ARTIFACTS.md location)
- **Success Criteria**: One criterion per selected finding
- **Flights**: List the flights from step 8b
- Populate all standard mission sections. Mark sections with no relevant content as "N/A" (e.g., Open Questions, Stakeholders).

#### 8b. Flights

Group the selected findings into as few flights as make sense, usually one, using the Architect's groupings as a starting point. Split only where findings carry separate risks.

Create each flight, spec plus an empty flight log, following the flight conventions in `.flightops/ARTIFACTS.md`:

- **Status**: `ready`. Maintenance flights skip the Pre-Flight phase because concrete fixes leave no open design decisions.
- **Mission**: link back to the maintenance mission.
- **Technical Approach**: per finding, the evidence and recommended fix, enough for `/mission-control:agentic-workflow` to design legs. Related findings share a leg; split only where a decision or a hard-to-reverse step needs its own checkpoint.
- Keep other sections to a line, or "N/A".

#### 8c. Update Report Backlink

After scaffolding, update the maintenance report's mission-link section — the one its format reserves for a scaffolded mission — with a link to the newly created mission.

## Output

The maintenance report. Close with the overall assessment, finding counts by severity, top recommendations, and any mission or squawks created.
