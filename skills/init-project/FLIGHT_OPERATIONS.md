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
- **Crew** — agents the Flight Director spawns (Developer, Reviewer, Architect, and others per `.flightops/agent-crews/`). Each starts with fresh context, does one job, and reports back. A crew agent is never the Flight Director.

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

## Project Crew & Phases

Each phase of the Flight Control workflow has a crew definition in `.flightops/agent-crews/`:

| Crew | Purpose |
|------|---------|
| `mission-design.md` | Crew for `/mission-control:mission` (e.g., Architect validates viability) |
| `flight-design.md` | Crew for `/mission-control:flight` (e.g., Architect reviews spec) |
| `leg-execution.md` | Crew for `/mission-control:agentic-workflow` (e.g., Developer + Reviewer) |
| `flight-debrief.md` | Crew for `/mission-control:flight-debrief` (e.g., Developer provides perspective) |
| `mission-debrief.md` | Crew for `/mission-control:mission-debrief` (e.g., Architect provides perspective) |

Crew files define: roles, models, interaction protocols, prompts, and signals. Customize these to change your project's agent configuration.

---

## Multi-Agent Workflow

Legs must be implemented by a **separate Developer instance** and reviewed by a **separate Reviewer instance** (or whatever crew is defined in `leg-execution.md`). The Flight Director designs legs and orchestrates — it does NOT implement code directly. This holds for squawks too, no matter how small the fix looks: the Flight Director spawns a Developer even for a one-line change.

The Reviewer has no knowledge of the Developer's reasoning — only the resulting changes. This separation provides objective code review. Use the `/mission-control:agentic-workflow` skill to drive this cycle.

---

## ⚠️ Leg Landing Checklist (MANDATORY)

**You MUST complete ALL of these before signalling `[LAND:leg]`:**

| Step | Action |
|------|--------|
| 1 | All acceptance criteria verified |
| 2 | Tests passing |
| 3 | **Update flight log** — Add leg progress entry (see below) |
| 4 | **Mark leg landed** — Update leg status to `landed` |

**Flight log entry MUST include:**
- Leg status, started date, completed date
- Changes Made (what was implemented)
- Verification (how acceptance criteria were confirmed)
- Any decisions, deviations, or anomalies

Refer to `.flightops/ARTIFACTS.md` for exact locations and formats.

---

## Workflow Signals

Emit at the end of your response, on its own line:

| Signal | When |
|--------|------|
| `[HANDOFF:review-needed]` | Artifact changes ready for validation |
| `[HANDOFF:confirmed]` | Review complete, no issues |
| `[BLOCKED:reason]` | Cannot proceed |
| `[BLOCKED:exceeds-squawk-scope]` | A squawk fix turned out to need design work — stop, revert, escalate |
| `[LAND:leg]` | Leg landed — Leg Landing Checklist complete, nothing committed |
| `[COMPLETE:squawk]` | Squawk(s) implemented, reviewed, and committed |

---

## Implementing a Leg

### Pre-Implementation
1. Read mission, flight, and leg artifacts
2. Read flight log for context from prior legs
3. Verify leg accuracy against existing code
4. **Update leg status** to `in-flight`
5. Present summary and get approval before proceeding

### Implementation
6. Implement to acceptance criteria
7. Run tests with a timeout — use the test runner's timeout flag (e.g., `--timeout`,
   `--test-timeout`, `-timeout`) so hanging tests fail fast instead of stalling.
   If a test hangs, kill it, isolate the hanging test, and fix the root cause before
   continuing. Log hanging tests and their resolution in the flight log.

### Post-Implementation
8. Propagate changes (project docs, flight artifacts if scope changed)
9. **Complete the Leg Landing Checklist above**
10. Signal `[LAND:leg]`

---

## Sorties — One Flight, No Mission

Some work needs a flight but not a mission: one outcome a user would notice, one cluster of design decisions, one flight. A **sortie** is a flight with no parent mission. It carries a short **charter** — outcome, why now, success criteria, constraints — in the mission's place, and is otherwise a flight in every respect: same artifact, same lifecycle, same crews, same execution and debrief. Planned via `/mission-control:sortie`; executed via `/mission-control:agentic-workflow sortie {NN}`; debriefed via `/mission-control:flight-debrief sortie {NN}`. Stored per `ARTIFACTS.md` (default `sorties/{NN}-{slug}/`).

**It's a sortie only if all four hold:**

1. One self-contained outcome — new or changed behavior, statable in one sentence, not a step toward a larger outcome
2. One cluster of design decisions, settled in one planning conversation
3. Fits one flight — typically 1-2 legs plus an optional HAT leg
4. No new subsystem and no cross-cutting architecture change

No design decisions and nothing new? It's a squawk. More than one decision cluster, or part of a larger initiative? It's a mission. Unlike a squawk, a sortie **may** touch a shared interface, a schema, or a security-sensitive surface — it gets the full flight review.

**A sortie never grows in place.** If flight design surfaces a second, independent cluster of decisions, the sortie is escalated to a mission and becomes its first flight. Once in flight, it lands or aborts with what its charter covers, and the rest becomes a new sortie or mission.

The flight debrief is a sortie's only debrief, so it also assesses the charter's success criteria and whether a sortie was the right vehicle.

---

## Squawks — Small Fixes Outside the Hierarchy

Not every fix deserves a mission. A **squawk** is a standalone artifact for work too small to plan: one defect, or one routine servicing update. It has no parent mission, no flight, no leg, and no debrief. Logged and completed via `/mission-control:squawk`; stored per `ARTIFACTS.md` (default `squawks/{id}-{slug}.md`).

**It's a squawk only if all four hold:**

1. One coherent item — a single defect or a single routine update
2. No design decisions — the approach is obvious, or found in one read pass
3. Bounded blast radius — no shared-interface, schema/migration, lifecycle, or security-sensitive changes
4. Verifiable by an existing test, or one new one

Fail any one, and it's a sortie, a flight, or a mission. **This gate is the whole point** — a squawk that starts growing is marked `escalated` and handed to `/mission-control:sortie`, `/mission-control:flight`, or `/mission-control:mission`, never quietly expanded. If you are implementing a squawk and the fix spreads beyond the reported surface, stop, revert, and emit `[BLOCKED:exceeds-squawk-scope]`.

**Types**: `defect` (something is broken) | `servicing` (dependency bump, config, lint rule, doc fix).
**Severity**: `grounding` (complete before further work in that area) | `routine` (carry to the next turnaround).
**Lifecycle**: `open → in-progress → completed`, or `deferred` / `escalated`. Deliberately *not* the flight/leg lifecycle — a squawk has no planning phase.

**Found a defect mid-flight that's outside the current flight's scope?** Log it as a squawk and defer it. Do not fold it into the leg you're on — that's how flights lose their shape. The squawk log is the holding pen those findings never had.

Every completed squawk gets an independent Reviewer, however trivial the change. The review is tightly scoped to the diff and batched across squawks so it stays cheap — but it always happens.

---

## Service Reports — Feedback to the Methodology

A squawk records a defect in *this* codebase. A **service report** records a defect in the *methodology* every project shares, and sends it upstream to the mission-control plugin as a GitHub issue. Filed via `/mission-control:service-report`; stored per `ARTIFACTS.md` (default `service-reports/{id}-{report-slug}.md`).

**Run it whenever you choose — typically after several missions.** Nothing invokes it automatically and no skill hands off to it. Flight and mission debriefs record methodology observations as they happen; this skill sweeps the whole accumulated corpus looking for the ones that turned out to be long-running patterns. A trend needs at least three **independent observations** — distinct occurrences, not documents mentioning them — spanning at least two missions. Mission debriefs restate their flight debriefs' observations, so the same occurrence appears twice in the corpus and counts once. Below the threshold it is an event, and events are what flood a tracker.

**A trend is reportable only if all five hold:**

1. Reproduces from the methodology alone — an operator on a different stack would hit it
2. Has an observed cost — rework, a re-run, a wrong artifact, a missed gate. Not "would be nicer if"
3. Not already fixed upstream — check the plugin versions the trend spans
4. Not project-owned surface — friction in `ARTIFACTS.md` or a crew file is a local edit, and a trend confined to them is proof it's worth making
5. Statable with **zero** project information

**Two rules are absolute.** Nothing is sent until you approve it — the search query, the issue body, a comment, a reaction, all of it. And if a finding cannot be said without project information, it is not filed; there is no workaround. Drafts are checked twice: mechanically against a deny-list built from your git remote, project name, identity, and paths, and then by a Redaction Reviewer looking for sentences that only make sense if you already know the project.

**Existing issues are searched first, and joining one is the normal outcome.** A hundred operators filing separate issues for one defect buries it; the same hundred adding occurrences to one issue specifies it. Report the difficulty, not the redesign — under 200 words, plain language, and a concrete generic example rather than an adjective.

The switch in `ARTIFACTS.md` fails closed: if upstream reporting is not affirmatively enabled there, the skill stops and asks rather than assuming. Set it to `disabled` where posting to public repositories is not permitted.

---

## Just-in-Time Planning

Flights and legs are created one at a time, not upfront.

| Reviewing... | Should exist | Should NOT exist yet |
|--------------|--------------|----------------------|
| Mission | Mission artifact | Flight artifacts (only listed) |
| Flight | Flight artifact | Leg artifacts (only listed) |
| Leg | Leg artifact | Ready to implement |

Listed flights/legs are **tentative suggestions** that evolve based on discoveries.

---

## Reviewing Artifacts

When reviewing a mission, flight, or leg:

1. Read the artifact thoroughly
2. Validate against project goals and existing code
3. Check for ambiguities or missing details
4. Make changes directly if needed
5. Describe any changes made
6. Signal `[HANDOFF:confirmed]` if no issues, or describe changes for validation

---

## Code Review Gate

```
Implement → Test → Review → Fix → Re-review → Complete
```

The gate runs **once per flight**, after the last autonomous leg lands, over all uncommitted changes from every leg (for squawks, once per turnaround).

| Severity | Action |
|----------|--------|
| Critical | Must fix |
| Major | Must fix |
| Minor | Fix if safe, else defer |

Deferred issues go in the flight log.

---

## ⚠️ Flight Review and Commit (MANDATORY)

**Once the FINAL leg of a flight has landed, the whole flight is reviewed and committed in one pass:**

| Step | Action |
|------|--------|
| 1 | **Review** — A Reviewer evaluates ALL uncommitted changes against every leg's acceptance criteria (Code Review Gate above); loop review → fix until `[HANDOFF:confirmed]` |
| 2 | **Mark legs completed** — Check off acceptance criteria and set every leg's status to `completed` |
| 3 | **Update flight** — Check off every leg in flight.md; add a flight completion entry to the flight log |
| 4 | **Update flight status** — Set `**Status**: landed` in flight.md |
| 5 | **Update mission** — Check off this flight in mission.md (a sortie has no mission — skip) |
| 6 | **Update project docs** — Ensure CLAUDE.md, README, and other docs reflect any new commands, endpoints, configuration, or APIs introduced during the flight |
| 7 | **Commit** — All code changes plus every updated artifact, following the Git Conventions in `ARTIFACTS.md` |
| 8 | Report the commit ref |

The Flight Director will then:
- Verify all legs show `completed` and the flight log covers every leg
- Open a draft PR with every leg checked off, signal `[COMPLETE:flight]`, and mark the PR ready for human review

The flight debrief is a separate step run via `/mission-control:flight-debrief`, which transitions the flight from `landed` to `completed`.

---

## Database Schema Changes

When a flight modifies database schemas:

1. **Include migration steps in the leg** — schema changes need explicit CREATE/ALTER statements or migration commands
2. **Verify migrations run** — acceptance criteria must include confirming the migration executed successfully against the live database
3. **Update SCHEMA docs** — if the project maintains a SCHEMA reference, update it in the same leg that creates the migration
4. **Test against real DB** — unit tests with mocks are not sufficient for schema changes; verify against the actual database

A table defined in SCHEMA but never created via migration is a gap — treat schema documentation and migration execution as a single atomic operation.

---

## Cryptography — Post-Quantum by Default

Post-quantum cryptography is the standard. Classical public-key algorithms — RSA, Diffie-Hellman, and elliptic-curve schemes (ECDH, ECDSA, EdDSA, X25519) — are quantum-vulnerable and being retired, and data encrypted with them today can be harvested now and decrypted later.

| Use | Standard |
|-----|----------|
| Key exchange | ML-KEM (FIPS 203), alone or hybridized with a classical exchange (e.g. TLS `X25519MLKEM768`) |
| Signatures | ML-DSA (FIPS 204) or SLH-DSA (FIPS 205); LMS/XMSS for firmware and code signing |
| Symmetric / hashing | AES-256; SHA-384 or stronger |
| Transport | TLS 1.3 |

1. **New code** — introducing classical-only public-key cryptography is a Major review finding, unless the flight records a design decision explaining why no post-quantum option is available yet and how it will be upgraded
2. **Existing code** — classical cryptography is debt: inventory where it is used and what it protects, and plan its migration. Prioritize secrets that must stay confidential for years, signatures that must verify for years (firmware, roots of trust), and anything hard to update after deployment
3. **Dependencies count** — libraries, services, and certificates the project relies on are part of the inventory, not just code it owns

---

## Behavior Tests

When verification needs **real-environment observation** that unit/integration tests can't provide — testing the running app's UI through a browser, hitting a real API, watching multi-component interactions across UI + DB + queue — author a **behavior test** spec inline during flight or leg planning.

A behavior test is a Zephyr-style two-column **Action | Expected Result** table (human-readable, human-performable) that runs via two live AI agents using the **Witnessed** pattern: an Executor performs each step's Actions; an independent Validator judges each step's Expected Results. The two roles stay alive across the entire test; the Flight Director drives the step cursor. Every action is judged by an agent that didn't perform it — that separation forces a colder verdict than self-judging.

Key concepts:
- **Observable** — a measurable property of the system the test cares about (toggle state, response code, file contents, log line). Borrowed from physics.
- **Apparatus** — the tool that measures the observable (browser MCP, curl, Read tool). The Executor scans available apparatus at run start and matches them against the spec's Observables Required list.
- **Testability discipline**: every Expected Result must reference an observable. If you can't write a measurable Expected Result, the system isn't observable at this layer — find a coarser surface or wire instrumentation.

Where things live:
- **Spec format**: `ARTIFACTS.md`'s "Behavior Test — Spec" section is authoritative.
- **Spec files**: `tests/behavior/{slug}.md` (or wherever ARTIFACTS.md configures).
- **Run logs**: `tests/behavior/{slug}/runs/{ts}.md` (committed). Evidence lives at an ephemeral path outside the project tree (`/tmp/behavior-tests/...`), never committed.
- **Crew (Executor + Validator) prompts**: `.flightops/agent-crews/behavior-tests-execution.md` (project-modifiable scaffolding shipped by `/mission-control:init-project`).

Workflow:
1. During flight or leg planning, identify a verification need that warrants a behavior test (e.g., "the new toggle must persist across page reload AND reach the backend AND survive a process restart").
2. Author the spec inline using the format in ARTIFACTS.md. Write it to the configured behavior-test directory.
3. Reference the spec slug in the parent artifact's acceptance criteria — e.g., the leg says "Run `/mission-control:behavior-test <slug>` to verify acceptance."
4. The operator (or the agentic-workflow at HAT time) invokes `/mission-control:behavior-test <slug>` to execute. The skill spawns the live Executor + Validator crew, drives the step loop, and writes a run log with verdict + evidence.

When NOT to use a behavior test:
- Pure logic / data transforms → unit tests.
- Strict equality on fixtures → unit / integration tests.
- One-shot verification you'll never re-check → debrief note.
- A single deterministic script can verify it → Playwright / pytest.

The behavior-test format is heavyweight (two live agents, evidence directory, run logs); use it for tests where the cost is justified by the value of real-environment observation.

---

## Key Principles

1. **Flight log is ground truth** — Read it first, update it always
2. **Never modify in-flight legs** — Create new ones instead
3. **Binary acceptance criteria** — Met or not met
4. **Log everything** — Decisions, deviations, anomalies
5. **Signal clearly** — End of response, own line
6. **Artifacts are the record** — Issues, debt, design gaps, and lessons go in flight logs, debriefs, and mission known-issues, never in Claude Code memory
7. **Never leak operator identity** — No machine usernames or absolute home paths in artifacts, code, tests, or commit messages; use repo-relative paths or `<username>` placeholders
