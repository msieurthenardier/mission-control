---
name: flight
description: Create technical flight specifications from missions. Use when breaking down a mission into implementable work or planning technical approach.
---

# Flight Specification

Create a technical flight spec from a mission.

**This skill produces documentation only.** Create and update Flight Control artifacts; never modify source files in the project.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist)
- A mission must exist before creating a flight. For work with no parent mission — one self-contained outcome with one cluster of design decisions — use `/mission-control:sortie`, which qualifies the work, agrees a short charter, and then runs this skill's design phases

## Workflow

### Phase 1: Context Gathering

Read these in parallel once ARTIFACTS.md has given you the locations.

1. **Read `.flightops/ARTIFACTS.md`** for how this project handles each artifact: its storage location, format, and any actions the project defines at create and transition time (e.g., transitioning a ticket, posting a notification). **If missing**: STOP and tell the user to run `/mission-control:init-project` first

2. **Read the parent mission** (for a sortie, its charter) — its outcome, its constraints, and which success criteria this flight addresses

3. **Check existing flights** — their status and any dependencies

4. **Check recent flight debriefs** — this mission's, plus any others that mention the area this flight touches (search for it rather than reading them all). Carry forward slow or flaky suites, persistent failures, growing skip lists, and unresolved concerns in this flight's likely scope

### Phase 1b: Upstream Reconnaissance

**Applies when** the flight sources work items from a prior artifact that cites specific code locations: a maintenance report, a debrief's outstanding follow-ups, an issue tracker, or a security audit. Cited items go stale as other flights land, so check them before designing legs. Do this in the same pass as Phase 2.

1. **Identify every item the source treats as outstanding work** — by intent, not by section name — and check each against current code
2. **Classify each item**:
   - **`confirmed-live`** — gap still exists
   - **`already-satisfied`** — code now does what the item asked; recommend retiring
   - **`partially-satisfied`** — some sub-points done; scope down
   - **`needs-human-recheck`** — cannot be verified from the repo (runtime state, external system, credentials)
   - **`drifted`** — location moved or symbol renamed; re-locate it, then classify
3. **Get the user's call in the Phase 3 message**: confirm retirements, accept partial scope, or override. Never drop an item silently; the user may keep one live that you think is satisfied
4. **Record the result when Phase 5 creates the artifacts**: a reconnaissance report in the flight log, one row per item (`{item-id} | {classification} | {evidence: file:line or "cannot verify from repo"} | {recommendation}`), and retired items as completed `[x]` entries with their evidence where the flight artifact lists its scope

### Phase 2: Code Interrogation

Read the code this flight will touch, enough to settle the technical approach: affected source, tests, and configuration, established patterns, and dependencies. Check whether the flight adds or modifies database tables, and if so which migration tooling and patterns the project uses.

### Phase 3: Crew Interview

Ask everything in one message: a brief summary of what you learned, an open invitation for approach preferences, priorities, and concerns, any reconnaissance classifications to confirm, and the technical questions that code and mission leave open. Give a recommended answer with each question. Settle from the code whatever the code can answer, and verify prerequisites yourself where you can. Include whether they want an optional HAT leg (see Leg Identification). Follow up only where an answer opens a real gap.

### Phase 4: Design Decisions

- Document each choice with its rationale and trade-off
- A decision that rests on an empirical premise has that premise verified before it's locked
- For any criterion verified against the real environment, the behavior test's **apparatus** (which measurement surface drives and observes it) is itself a design decision. **Audit it on both axes: can it *act* as a real actor would, and can it *observe*, through an existing surface, everything the acceptance criteria assert?** Cite the code for both the act path and the read path (the endpoint, projection, or log the assertion consumes). A skipped observability audit surfaces mid-flight as a test-only seam added reactively

### Phase 5: Spec Creation

Persist the flight artifact following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none).

Also create the flight log artifact (empty, ready for execution notes), likewise per its ARTIFACTS.md conventions.

**Behavior tests.** If an acceptance criterion needs real-environment observation that unit and integration tests can't cover (UI flows, multi-component interactions, AI agent behavior), draft a **behavior test** spec now, before legs are locked, following `${SKILL_DIR}/../behavior-test/AUTHORING.md`. Reference its slug in the flight's Verification section. Don't author one speculatively.

### Phase 5b: Design Review

Spawn an Architect agent in the background to validate the flight spec against the real codebase, and start Phase 6 without waiting for it.

Read `.flightops/agent-crews/flight-design.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/flight-design.md`).

**Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Phase file `flight-design.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

1. **Spawn an Architect agent** in the project context (Task tool, `subagent_type: "general-purpose"`)
   - Provide the "Review Flight Design" prompt from the flight-design phase file's Prompts section
   - In addition to the crew prompt, instruct the Architect: if the flight introduces or changes cryptography (key exchange, signatures, certificates, TLS, token signing), the design must choose post-quantum algorithms (ML-KEM or hybrid for key exchange, ML-DSA/SLH-DSA for signatures, TLS 1.3), or record a design decision explaining why none is available yet and how it will be upgraded
   - The Architect provides a structured assessment: approve, approve with changes, or needs rework
2. **Incorporate feedback** — update the flight artifact to address issues raised
   - High-severity issues: must fix before proceeding
   - Medium-severity issues: fix unless there's a clear reason not to
   - Low-severity issues and suggestions: apply at discretion
3. **Re-review only if** the assessment was "needs rework", or a fix or the operator replaced a design decision
   - Limit it to what changed. Continue the same Architect if a `SendMessage` tool is available; otherwise spawn a new one with the changed sections and the issues they address
   - **Max 2 design review cycles** — if issues persist after 2 rounds, escalate to human

### Phase 6: Iterate

1. Present the spec in one message, saying that the design review is still running. Point out the design decisions, the leg breakdown, and anything that needs a decision
2. When the review arrives, tell the user only what changed and what now needs their call
3. Refine until approved. Approval comes after the review is in
4. On approval, set the flight status to `ready`, performing any transition-time handling ARTIFACTS.md defines (a sortie re-checks its gate first)

## Guidelines

### Flight Sizing

Size flights by decision and risk scope, not effort or duration:
- Resolves one coherent cluster of design decisions — open questions that can be settled in a single planning conversation
- Breaks into 1-4 legs typically — each a coherent feature slice; often 1-2 plus an optional HAT leg
- Has a clear, verifiable objective
- Addresses specific mission criteria (for a sortie, the charter's criteria)

**Too small**: No flight-level design decisions to resolve — a single obvious change
**Too large**: Spans multiple independent design-decision clusters or risk domains that each warrant their own planning conversation and review gate — sheer volume of implementation work is not by itself too large

### Leg Identification

Break flights into legs based on decision and risk boundaries, not effort:
- Each leg is a coherent feature slice — atomic (independently completable), with clear inputs and outputs, carrying its own tests and doc updates
- Default to few, large legs; add a boundary only where a mid-flight human decision or a risky, hard-to-reverse step (schema migration, interface break) needs its own checkpoint
- Do NOT split by task type — model, endpoint, validation, and tests belong in one leg; an implementing agent carries the full slice in one pass
- Consider dependencies between legs

**For interface changes**: Identify consumers that need updates

**For carry-forward debt from prior debriefs**: when multiple small items touch the same files or directories, bundle them into a single shared-surface leg rather than scheduling separate flights or letting them decay. Items that don't share a surface stay separate.

**For schema changes**: Migration creation and execution belong in the same leg as the schema change; verify against the live database, not just mocks

**For HAT and alignment**: In the interview, offer an optional HAT (human acceptance test) and alignment leg: the agent walks the user through verification steps, fixing issues until they are satisfied. Mark it optional in the breakdown.
- The operator chooses between a HAT per flight and one broader session at the end of the mission. Size it to the work it reviews, and plan for flexibility rather than a fixed checklist
- Behavior changes are legitimate HAT outcomes; they route through the fix-vs-feature gate in `/mission-control:agentic-workflow`
- When acceptance is pinned by behavior specs or other external readers, record the contract they depend on (ids, routes, shapes) in a design decision. A HAT change to that contract is a deliberate spec re-author, not an inline fix
- Where the surface shares state with something the operator won't be looking at (another window, session, or client), include at least one such state in the walk

### Pre-Flight Rigor

- Before the flight is `ready`, open questions are resolved and prerequisites verified, not assumed
- **Environment conflicts**: Flights introducing network services (ports, databases, containers) must check for conflicts with existing services on the developer's machine during planning. Ask: "What else is running that could conflict?"
- **Behavior-test execution prerequisites**: When a flight names a behavior test as an acceptance gate, record as a prerequisite — verified at planning — the apparatus-audited environment (running instance, live browser/MCP, fixtures). Probe the apparatus before the flight lands.

### Changes in Flight

Once `in-flight`, a flight may still be modified (e.g., changing planned legs) as long as the flight log captures the change and rationale.
