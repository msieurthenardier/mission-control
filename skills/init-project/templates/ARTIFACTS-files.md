# Artifact System: Filesystem

This project stores Flight Control artifacts as markdown files in the repository.

## Directory Structure

```
{project-root}/
├── missions/
│   └── {NN}-{mission-slug}/
│       ├── mission.md
│       ├── mission-debrief.md
│       └── flights/
│           └── {NN}-{flight-slug}/
│               ├── flight.md
│               ├── flight-log.md
│               ├── flight-debrief.md
│               └── legs/
│                   └── {NN}-{leg-slug}.md
├── sorties/
│   └── {NN}-{sortie-slug}/                 ← standalone flight, no parent mission
│       ├── flight.md
│       ├── flight-log.md
│       ├── flight-debrief.md
│       └── legs/
│           └── {NN}-{leg-slug}.md
├── maintenance/
│   └── {YYYY-MM-DD}.md
├── squawks/
│   └── {id}-{squawk-slug}.md
├── service-reports/
│   └── {id}-{report-slug}.md
└── tests/
    └── behavior/
        ├── {slug}.md                       ← behavior-test spec (committed)
        └── {slug}/runs/
            └── {YYYY-MM-DD-HH-MM-SS}.md    ← run log (committed)

# Evidence directory lives at an ephemeral path OUTSIDE the project tree:
#   /tmp/behavior-tests/{project-slug}/{slug}/{YYYY-MM-DD-HH-MM-SS}/
# Never written into tests/behavior/. Holds screenshots, snapshot dumps,
# eval JSON, log captures. Local-only; cheap to regenerate by re-running.
# Two reasons: (a) PII risk in screenshots/snapshots, (b) repo bloat.
```

## Naming Conventions

- **Slugs**: Lowercase, kebab-case, derived from title (e.g., "User Authentication" → `user-authentication`)
- **Sequence numbers**: Missions, flights, and legs use two-digit prefixes (`01`, `02`, etc.) for ordering
- **Sortie numbers**: Two-digit prefixes like missions (`01`, `02`, …), on their own project-wide sequence, widening past `99` as needed
- **Squawk ids**: Monotonically increasing integers, project-wide, zero-padded to a minimum of four digits and widening past that as needed (`0001`, `0002`, … `9999`, `10000`, …). Unbounded by design — a long-lived project will pass any fixed width. Never reused, even after a squawk is completed or escalated.
- **Service report ids**: Same scheme as squawk ids, on a separate sequence.

---

## Git Conventions

How flight work is named in version control. Skills read these — adjust them to match your VCS conventions.

- **Flight branch**: `flight/{number}-{slug}` — created at flight start (`git checkout -b flight/{number}-{slug}`)
- **Commit subject**: `flight/{number}: {description}`, with a `Mission: {mission-number}` trailer
- **Sortie branch**: `sortie/{number}-{slug}` — created at sortie execution start
- **Sortie commit subject**: `sortie/{number}: {description}`
- **Squawk branch**: `squawk/{id}-{slug}` for a single squawk; `squawk/turnaround-{YYYY-MM-DD}` when completing a batch of two or more
- **Squawk commit subject**: `squawk/{id}: {description}` for a single squawk; `squawk: turnaround {YYYY-MM-DD}` for a batch, with a `Squawks: {id}, {id}` trailer listing every id completed

---

## Core Artifacts

### Mission

| Property | Value |
|----------|-------|
| Location | `missions/{NN}-{slug}/mission.md` |
| Created | During mission planning |
| Updated | Until status changes to `active` |

**Format:**

```markdown
# Mission: {Title}

**Status**: planning | active | completed | aborted

## Outcome
What success looks like in human terms.

## Context
Why this mission matters now. Background information.

## Success Criteria
- [ ] Criterion 1 (observable, binary)
- [ ] Criterion 2
- [ ] Criterion 3

## Stakeholders
Who cares about this outcome and why.

## Constraints
Non-negotiable boundaries.

## Environment Requirements
- Development environment (devcontainer, local toolchain, cloud IDE)
- Runtime requirements (GUI, audio hardware, network access)
- Special tooling (Docker, specific CLI versions)

## Open Questions
Unknowns that need resolution during execution.

## Known Issues
Emergent blockers and issues discovered during execution. Add items here as flights surface problems that affect the broader mission — things not anticipated during planning but visible at the mission level.

- [ ] {Issue description} — discovered in Flight {N}, affects {scope}

## Flights

> **Note:** These are tentative suggestions, not commitments. Flights are planned and created one at a time as work progresses. This list will evolve based on discoveries during implementation.

- [ ] Flight 1: {description}
- [ ] Flight 2: {description}
- [ ] Flight N *(optional)*: Alignment — vibe coding session for creative collaboration and hands-on adjustments
```

---

### Flight

| Property | Value |
|----------|-------|
| Location | `missions/{mission}/flights/{NN}-{slug}/flight.md` |
| Created | During flight planning |
| Updated | Until status changes to `in-flight` |

**Format:**

```markdown
# Flight: {Title}

**Status**: planning | ready | in-flight | landed | completed | aborted
**Mission**: [{Mission Title}](../../mission.md)

## Contributing to Criteria
- [ ] {Relevant success criterion 1}
- [ ] {Relevant success criterion 2}

---

## Pre-Flight

### Objective
What this flight accomplishes (one paragraph).

### Open Questions
- [ ] Question needing resolution
- [x] Resolved question → see Design Decisions

### Design Decisions

**{Decision Title}**: {Choice made}
- Rationale: Why this choice
- Trade-off: What we're giving up

### Prerequisites
- [ ] {What must be true before execution}

---

## In-Flight

### Technical Approach
How the objective will be achieved.

### Legs

> **Note:** These are tentative suggestions, not commitments. Legs are planned and created one at a time as the flight progresses. This list will evolve based on discoveries during implementation.

- [ ] `{leg-slug}` - {Brief description}
- [ ] `{leg-slug}` - {Brief description}
- [ ] `hat-and-alignment` *(optional)* - Guided HAT (human acceptance test) session with iterative fixes

---

## Post-Flight

### Verification
How to confirm the flight achieved its objective.
```

---

### Leg

| Property | Value |
|----------|-------|
| Location | `missions/{mission}/flights/{flight}/legs/{NN}-{slug}.md` |
| Created | Before leg execution |
| Updated | Never once `in-flight` (immutable) |

**Format:**

```markdown
# Leg: {slug}

**Status**: planning | ready | in-flight | landed | completed | aborted
**Flight**: [{Flight Title}](../flight.md)

## Objective
Single sentence: what this leg accomplishes.

## Context
Only what the implementing agent cannot get from the code: the flight design decisions that apply, learnings from prior legs, and any state that must already exist.

## Acceptance Criteria
- [ ] {Specific, observable criterion} — verify: `{command or check}`
- [ ] {Criterion} — verify: `{command or check}`

## Implementation Guidance
Non-obvious constraints, edge cases, and code citations. Leave routine steps to the implementer.

---

## Post-Completion
Completion steps — status transitions, flight-log update, checking off in the parent flight, and commit — are Flight Control protocol, driven by the execution workflow. Not repeated here.
```

---

### Sortie

| Property | Value |
|----------|-------|
| Location | `sorties/{NN}-{slug}/flight.md` |
| Created | During sortie planning |
| Updated | Until status changes to `in-flight` |
| Managed by | `/mission-control:sortie` (planning), then the flight skills |

A sortie is a **flight with no parent mission**: one self-contained outcome with one cluster of design decisions, fitting one flight. Its directory holds the same files as a flight's — flight log, debrief, and `legs/` — in the same formats. The sortie artifact uses the Flight format above, with the mission link and contributing criteria replaced by a short **charter** that carries what the mission would have: outcome, why now, success criteria, constraints. Wherever the flight debrief format refers to the mission, the charter stands in.

**Format:**

```markdown
# Sortie: {Title}

**Status**: planning | ready | in-flight | landed | completed | aborted

## Charter

### Outcome
One sentence, in human terms: what is different for the user when this lands.

### Why Now
What prompted this work.

### Success Criteria
- [ ] Criterion 1 (observable, binary)
- [ ] Criterion 2

### Constraints
Non-negotiable boundaries, if any.

---

## Pre-Flight
{Continues exactly as the Flight format: Objective, Open Questions, Design Decisions,
Prerequisites, In-Flight, Post-Flight.}
```

---

### Squawk

| Property | Value |
|----------|-------|
| Location | `squawks/{id}-{slug}.md` |
| Created | When a small defect or routine servicing item is logged |
| Updated | At completion, defer, or escalate time |
| Managed by | `/mission-control:squawk` |

A squawk stands **beside** the mission → flight → leg hierarchy, not inside it: no parent, no debrief. It covers work too small to warrant a mission — a single defect or a single routine update, with no design decisions, a bounded blast radius, and a clear way to verify. Anything failing those conditions is escalated to a flight or mission rather than grown in place.

**Format:**

```markdown
# Squawk {id}: {Title}

**Status**: open | in-progress | completed | deferred | escalated
**Type**: defect | servicing
**Severity**: grounding | routine
**Reported**: {YYYY-MM-DD}
**Completed**: {YYYY-MM-DD | —}

## Report
What was observed. For a defect: the symptom, where it shows up, how to reproduce.
For servicing: what needs updating and why now.

## Evidence
Durable citations — `file:symbol`, a failing command and its output, a version delta.
A few lines, not an investigation.

## Corrective Action
*(written at completion)*
What was changed, and why that fix rather than another.

## Verification
How the fix was confirmed — the command run, the test added, the observation made.

## Sign-Off
*(written at completion)*
**Reviewer**: {reviewer agent or human}
**Verdict**: confirmed

## Disposition
*(only for deferred or escalated squawks)*
**Deferred**: {reason} — revisit when {trigger}
**Escalated**: {which qualification criterion it failed and what was found} →
[{Sortie, Flight, or Mission Title}]({path})
```

---

### Service Report

| Property | Value |
|----------|-------|
| Location | `service-reports/{id}-{slug}.md` |
| Created | When a sweep reports a methodology trend upstream, or withholds one |
| Updated | When upstream accepts, declines, or supersedes it |
| Managed by | `/mission-control:service-report` |

**Upstream reporting**: unset

*(Set to `enabled` or `disabled`. This gate fails closed: while it reads `unset`, or the line is
missing, `/mission-control:service-report` stops and asks rather than assuming consent. Set it to
`disabled` where posting to public repositories is not permitted. Per-report approval of the exact
text still applies when it is `enabled` — this switch decides whether the channel exists at all.)*

A service report carries one recurring Flight Control **methodology** trend back to the plugin as a GitHub issue. It is not about this project: a squawk records a defect in this codebase, a service report records a defect in the methodology every project shares. Created only when the operator runs `/mission-control:service-report`, which sweeps the accumulated debriefs for patterns — typically after several missions, on no cadence.

The artifact is the local audit trail of exactly what left the project, and the evidence trail the next sweep reads to know this trend was already reported. It may reference local debriefs, flights, and missions; the submitted text never does.

**Format:**

```markdown
# Service Report {id}: {Title}

**Status**: draft | submitted | merged | withheld | accepted | declined | superseded
**Reported**: {YYYY-MM-DD}
**Occurrences**: {N} distinct occurrences across {M} missions *(or "below threshold — operator override")*
**Span**: {YYYY-MM} to {YYYY-MM}
**Plugin versions**: {first seen}–{latest seen}
**Upstream**: {issue URL, or —}

## Trend
The pattern in methodology terms, and what it has cost across occurrences. A few lines.

## Evidence
*(local references; never submitted)*
The debriefs, flights, and missions the observations came from.

## Gate
Which of the five qualification criteria were checked, and the outcome. Include the
root-cause test that justified clustering these observations as one trend.

## Prior Art
What the search found: existing issues, PRs, or this project's earlier reports, and the
classification — new | recurred on #{N} | variant of #{N} | duplicate of #{N} | already
fixed upstream.

## Redaction
**Reviewer verdict**: clear
**Approved by operator**: {YYYY-MM-DD}

## Submitted
*(the exact text sent upstream — title, then body, in a fenced block. Nothing else left the project.)*

## Disposition
*(once upstream responds)*
**Accepted**: fixed in {version or PR}
**Declined**: {reason given}
**Superseded**: folded into #{N}
```

---

## Supporting Artifacts

### Flight Log

| Property | Value |
|----------|-------|
| Location | `missions/{mission}/flights/{flight}/flight-log.md` |
| Created | When flight is created |
| Updated | Continuously during execution (append-only) |

**Format:**

```markdown
# Flight Log: {Flight Title}

**Flight**: [{Flight Title}](flight.md)

## Leg Progress

### {Leg Name}
**Status**: landed | completed | in-flight | aborted
**Started**: {timestamp}
**Completed**: {timestamp}
**Changed**: {one or two lines}
**Files**: {every file touched; needed to undo one leg, since legs share one uncommitted tree}
**Verified**: {how the acceptance criteria were confirmed}

---

*Add the sections below only when there is something to record.*

## Decisions
{Runtime decision not in the plan, why it was needed, and its effect on later legs}

## Deviations
{What the flight specified, what was done instead, and why}

## Anomalies
{What happened, severity (blocking | degraded | cosmetic), and how it was handled or "unresolved"}

## Flight Director Notes
{Orchestration decisions and their rationale}
```

---

### Flight Debrief

| Property | Value |
|----------|-------|
| Location | `missions/{mission}/flights/{flight}/flight-debrief.md` |
| Created | After flight lands or diverts |
| Purpose | Post-flight analysis and lessons learned |

**Format:**

```markdown
# Flight Debrief: {Flight Title}

**Date**: {debrief date}
**Flight**: [{Flight Title}](flight.md)
**Status**: {landed | aborted}
**Duration**: {start} - {end}
**Legs Completed**: {X of Y}
**Plugin version**: {installed mission-control version}

## Outcome
{Was the objective met, and which mission or charter criteria did it advance? Met / not met per criterion.}

## Findings
{What worked, what did not, notable deviations, technical debt, and test-suite metrics. State each finding once, with its cause.}

## Methodology Observations
{Where Flight Control itself got in the way. Per observation: what the methodology did,
what was expected instead, what it cost, and which skill and phase. Recorded, not judged.
A later /mission-control:service-report sweep reads these across missions, and a vague
entry is invisible to it. Omit if none.}

## Action Items
- [ ] {Concrete follow-up, most important first; squawk id if logged}
```

---

### Mission Debrief

| Property | Value |
|----------|-------|
| Location | `missions/{NN}-{mission}/mission-debrief.md` |
| Created | After mission completes or aborts |
| Purpose | Post-mission retrospective and methodology improvements |

**Format:**

```markdown
# Mission Debrief: {Mission Title}

**Date**: {debrief date}
**Mission**: [{Mission Title}](mission.md)
**Status**: {completed | aborted}
**Duration**: {start} - {end}
**Flights Completed**: {X of Y}
**Plugin version**: {installed mission-control version}

## Outcome Assessment

### Success Criteria Results
| Criterion | Status | Notes |
|-----------|--------|-------|
| {criterion} | {met/not met} | {notes} |

### Overall Outcome
{Did we achieve what we set out to do, and was it still the right goal?}

## Findings
{Patterns across flights: what worked, what did not, and what to carry forward. State each once and cite the flight; do not re-summarize the flight debriefs.}

## Methodology Feedback
{Improvements to Flight Control process itself. Per finding: what happened, what it
cost, which skill and phase, the plugin version in use, how many of this mission's
flights it occurred in, and its destination — local fix, local lesson, or methodology
observation. Observations are recorded here, not reported; a later
/mission-control:service-report sweep reads them across missions. Note that findings
here restate flight-debrief observations — the sweep counts the occurrence once.}

## Action Items
- [ ] {Follow-up work}
- [ ] {Process improvements}
```

---

### Maintenance Report

| Property | Value |
|----------|-------|
| Location | `maintenance/{YYYY-MM-DD}.md` |
| Created | After a mission or ad-hoc, during routine maintenance |
| Purpose | Codebase health assessment and maintenance recommendation |

**Format:**

```markdown
# Maintenance Report: {YYYY-MM-DD}

**Date**: {report date}
**Triggered by**: [{Mission Title}](missions/{NN}-{slug}/mission.md) *(optional — omit if ad-hoc)*
**Assessment**: {Flight Ready | Maintenance Required}

## Categories Inspected
{Numbered list of categories that were checked}

## Executive Summary
{2-3 sentence overview of codebase health and key findings}

## Findings by Category

### Category {N}: {Name}

| # | Finding | Severity | New/Known | Recommendation |
|---|---------|----------|-----------|----------------|
| {n} | {title} | {severity} | {new/known} | {recommendation} |

**Details:**
{Per-finding evidence with file paths and line numbers}

## Severity Summary

| Severity | Count |
|----------|-------|
| Critical | {N} |
| Action Required | {N} |
| Advisory | {N} |
| Pass | {N} |

## Known Debt Carried Forward
{Debt items from debriefs that were acknowledged but not addressed, or "None — no prior debt context"}

## Recommendations
1. {Most impactful recommendation}
2. {Second recommendation}
3. {Third recommendation}

## Maintenance Mission
{Link to scaffolded mission if created, or "Not required — codebase is flight ready"}
```

---

### Behavior Test — Spec

| Property | Value |
|----------|-------|
| Location | `tests/behavior/{slug}.md` |
| Created | Inline during planning conversations (flight, leg, mission, debrief, maintenance). See the authoring guide (`AUTHORING.md`) shipped with the mission-control plugin's behavior-test skill. |
| Updated | When the spec drifts from observed system behavior |
| Purpose | Re-runnable, AI-driven, multi-step acceptance test against real UI / API / shell / filesystem |
| Run via | `/mission-control:behavior-test {slug}` |

The run skill executes tests using the **Witnessed** verification pattern — every action is judged by an independent Validator agent. The pattern guarantees that the agent that did the work is never the same agent that decides whether the work was correct.

**Format:**

```markdown
# Behavior Test: {Title}

**Slug**: `{slug}`
**Status**: draft | active | archived
**Created**: {YYYY-MM-DD}
**Last Run**: {YYYY-MM-DD-HH-MM-SS | never}
**Cache:** *(optional; default `cold`. Set to `warm` to skip cache-defeat — see AUTHORING.md "Cache mode".)*

## Intent
One paragraph: what this test verifies and why this paradigm fits (vs unit/integration tests).

## Preconditions
- Environment / fixture state required before running.
- Each precondition is operator-checkable; the run skill confirms readiness before spawning agents.

## Observables Required
What kinds of observables the test reads — and which apparatus (MCP / tool) measures each. The Executor discovers apparatus by name pattern at run time.

- browser (DOM state, page content — measured via chrome-devtools, playwright, or similar)
- shell (stdout, stderr, exit code — measured via Bash)
- http (response status / body / headers — measured via curl via shell or dedicated MCP)
- filesystem (file contents, directory listings — measured via Read / Write / Bash)

## Steps

| # | Actions | Expected Results |
|---|---------|------------------|
| 1 | Navigate browser to `{url}`. Wait for `{element}`. Click `{element}`. | `{observable result}` — e.g., page loads, toggle is in expected state, etc. |
| 2 | (Setup row, no judgment) | (empty) |
| 3 | (Wait point, no actions) | Within `{timeout}`, `{observable result}`. |
| 4 | Multi-action: do X, then do Y, then do Z. | Multi-expectation: A is true AND B is true. |

**Row conventions:**
- One row = one logical checkpoint (may bundle multiple actions + multiple expected results).
- Actions and Expected Results are in plain English — human-performable.
- Empty Actions = wait point; the Executor idles while the Validator polls.
- Empty Expected Results = pure setup; the Validator skips judgment.
- Use `[a11y]` marker in Expected Results to flag accessibility-relevant checks (picked up by the optional Accessibility Validator).

## Out of Scope
What this test does NOT verify (link related tests).

## Variants (optional)
Parametrized re-runs with different inputs.
```

---

### Behavior Test — Run Log

| Property | Value |
|----------|-------|
| Location | `tests/behavior/{slug}/runs/{YYYY-MM-DD-HH-MM-SS}.md` |
| Created | At the end of each `/mission-control:behavior-test {slug}` invocation |
| Purpose | Per-run record: verdict, per-step results, Executor + Validator trace, evidence references |

**Format:**

```markdown
# Behavior Test Run: {slug} — {timestamp}

**Spec**: [{slug}.md](../{slug}.md)
**Status**: pass | fail | partial | aborted
**Started**: {iso8601}
**Completed**: {iso8601}
**Evidence (ephemeral, not committed)**: `/tmp/behavior-tests/{project-slug}/{slug}/{ts}/`

## Summary
{n_pass} / {n_total} checkpoints passed. {n_fail} failed; {n_inconclusive} inconclusive.

## Checkpoint Results

### Checkpoint {N} — {PASS | FAIL | INCONCLUSIVE | SKIPPED}
- **Observed**: {actions taken and raw state, in a line or two}
- **Verdict**: {validator's reasoning against the Expected Result}
- **Evidence**: `step-N-screenshot.png`
- **Operator decision**: {continued | halted | rerun-checkpoint} (only when the checkpoint failed)

## Orchestrator Notes
{Execution mode, cache mode, re-spawns, and operator interventions.}
```

**Evidence directory**: `/tmp/behavior-tests/{project-slug}/{slug}/{ts}/` — outside the project tree, never committed. Holds screenshots, snapshot dumps, response bodies, file captures referenced by the run log. Skipping commit is deliberate: evidence routinely captures operator-visible UI (member lists, real-name peers, profile chrome) and would be repo bloat. Re-derive by re-running the spec.

---

## Status Encoding

Each artifact records its status in a `**Status**:` line (shown in the Format blocks above). Use that one encoding — don't split status across frontmatter and status lines. The valid status values and lifecycle for each artifact type are Flight Control protocol, owned by the skills; this file records status, it doesn't define the value set.

## Conventions

Project policies chosen at init — revise to taste:

- **Debriefs**: Created after completion, may be updated with follow-up notes
