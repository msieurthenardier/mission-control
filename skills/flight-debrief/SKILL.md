---
name: flight-debrief
description: Post-flight analysis for continuous improvement. Use after a flight has landed to capture lessons learned and improve the methodology.
---

# Flight Debrief

Perform comprehensive post-flight analysis for continuous improvement.

**This skill produces documentation only.** Create and update Flight Control artifacts; never modify source files in the project.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist)
- A flight must have status `landed` before debriefing

## Sorties

A sortie (`/mission-control:flight-debrief sortie {number}`) is a flight with no parent mission, planned via `/mission-control:sortie`. It is debriefed exactly like any flight, and this debrief is the only one it gets — there is no mission debrief behind it. So for a sortie, this skill also does the small part of a mission debrief that applies: assess the charter's success criteria (Phase 3), ask whether a sortie was the right vehicle (Phase 4), and check whether routine maintenance is due (Phase 8). Wherever a step below refers to the mission, read the sortie's charter.

## Workflow

### Phase 1: Context Loading

1. **Verify project is initialized**
   - Check if `.flightops/ARTIFACTS.md` exists
   - **If missing**: STOP and tell the user to run `/mission-control:init-project` first
   - Do not proceed without the artifact configuration

2. **Read the artifact configuration**
   - Read `.flightops/ARTIFACTS.md` for how this project handles each artifact — its storage location, format, and any actions the project defines at create and transition time (e.g., transitioning a ticket, posting a notification)

3. **Check where the debrief will land**
   - The debrief writes artifacts — the debrief itself, any squawks logged in Phase 6, and the flight's status change — and leaves committing them to the operator. Before writing any of them, determine whether the flight's PR has merged
   - **Not merged**: the debrief belongs on the flight branch, in the flight's PR
   - **Merged**: the debrief belongs on a new branch. Tell the operator before writing anything

4. **Load flight documentation**
   - Read the mission for overall context and success criteria (for a sortie, its charter)
   - Read the flight for objectives, design decisions, and checkpoints
   - Read ALL legs to understand the planned implementation
   - Read the complete flight log for ground truth on what happened

5. **Load project context**
   - Read the project's `README.md` and `CLAUDE.md` (at the root or in `.claude/`)
   - Identify key implementation files from leg outputs and flight log

6. **Examine actual implementation**
   - Read files created or modified during the flight
   - Compare intended vs actual implementation
   - Note deviations, workarounds, or unexpected discoveries

### Phase 2: Crew Debrief Interviews

Read `.flightops/agent-crews/flight-debrief.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/flight-debrief.md`).

**Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Phase file `flight-debrief.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

#### Developer Interview
1. **Spawn a Developer agent** in the project context (Task tool, `subagent_type: "general-purpose"`)
   - Provide the "Debrief Interview" prompt from the flight-debrief phase file's Prompts section
   - The Developer examines code changes, test coverage, patterns, and technical debt
   - In addition to the crew prompt, the Flight Director directly instructs the Developer to: run the full test suite once, capture per-suite wall-clock timing, pass/fail counts (with names of any failing tests), skipped/ignored counts, and any flakes observed on the run; then read prior flight debriefs in the project and compare current metrics against any earlier numbers they find. Report findings as narrative — naming suites, quoting deltas, and proposing likely causes when visible from this flight's changes. Also count the tests this flight added, by layer, and name any that duplicate existing coverage.
   - The Developer provides structured debrief input

#### Architect Interview
1. **Spawn an Architect agent** in the project context (Task tool, `subagent_type: "general-purpose"`)
   - Provide the "Debrief Design Review" prompt from the flight-debrief phase file's Prompts section
   - The Architect compares planned design decisions against actual implementation
   - The Architect evaluates whether the flight design held up and provides feedback for future flights
   - This closes the design feedback loop — the same role that reviewed the spec now evaluates the outcome

#### Human Interview
Brief questions to capture insights documents may miss. Keep this lightweight — 2-3 questions max based on what you observed in the flight log.

- **On anomalies/deviations**: "The log mentions [X] — what drove that decision?"
- **On leg quality**: "Were any leg specs unclear or missing key context?"
- **On blockers**: "What slowed you down most? Was it predictable?"

Skip the human interview if the flight log is comprehensive and there are no obvious gaps.

### Phase 3: Deep Analysis

Synthesize Developer input, Architect input, human input, and document analysis across multiple dimensions:

#### Outcome Analysis
- Did the flight achieve its objective?
- Which mission success criteria did this flight advance?
- For a sortie: was each of the charter's success criteria met? Record met / not met with a note per criterion, the way a mission debrief assesses a mission's criteria, wherever the project's flight debrief format keeps its outcome assessment
- Were all checkpoints met?
- What value was delivered?

#### Process Analysis
- How accurate were the leg specifications?
- Were there gaps requiring improvisation?
- Did the leg sequence make sense?
- Were legs appropriately sized?
- Did acceptance criteria prove verifiable?

#### Technical Analysis
- What technical decisions were made during flight that weren't planned?
- Were there architectural surprises?
- What technical debt was introduced?
- Does implementation align with project conventions?

#### Test Metrics Capture
- Run the full test suite as part of the debrief and record metrics: per-suite wall-clock timing, pass/fail counts, skipped/ignored tests, and any flakes observed on this run.
- Read prior flight debriefs in this project for earlier metrics observations. Compare current numbers against whatever priors exist.
- Record tests added by layer and any redundancy found; consolidation is a valid follow-up action.
- Surface meaningful changes — significant slowdowns, new failures, growing skip lists, recurring flakes — as narrative observations in whichever existing section best fits (Technical, Key Learnings, or What Could Be Improved).
- If this is the first flight to capture metrics, the numbers seed comparisons for future flights.

#### Deviation Analysis
- What deviations occurred and why?
- Were deviations captured in the flight log?
- Should any deviations become standard practice?

#### Knowledge Capture
- What was learned that should be documented?
- Are there reusable patterns that emerged?
- Are README or CLAUDE.md updates needed?

### Phase 4: Skill Effectiveness Analysis

Evaluate whether the Flight Control skills (the mission-control plugin) could be improved.

**This phase records; it does not report, and it does not judge.** One flight cannot tell a methodology defect from one awkward afternoon. What it can do is leave a good record.

That record is read twice: by `/mission-control:mission-debrief`, which counts recurrence across the mission (a sortie has no mission debrief, so its record goes straight to the sweep), and much later by `/mission-control:service-report`, which the operator runs when they choose — typically after several missions — to sweep every debrief in the project for observations that turned out to be long-running patterns. A vague entry here is invisible to both.

So be concrete even when the observation feels minor, and especially then. For each one, note what the skill did, what was expected instead, what it cost — rework, a re-run, a wrong artifact, a missed gate — which skill and phase it happened in, and the **installed plugin version** (read `.claude-plugin/plugin.json` from the installed plugin, or take it from `claude plugin list`). The version is what later tells a sweep whether a difficulty survived a release, and it cannot be recovered afterwards.

Record these where the project's flight debrief artifact keeps methodology observations. Two years of debriefs are only as useful as the worst-written entry in them.

#### Mission Skill
- Did the mission provide adequate context?
- Were success criteria clear and measurable?

#### Sortie Skill (sorties only)
- Did the charter provide adequate context, and were its criteria clear and measurable?
- Was a sortie the right vehicle? Say so concretely if the work behaved like a squawk (no real design decisions) or like a mission (a second decision cluster surfaced, the legs outgrew the soft limit, or the charter kept being reinterpreted)

#### Flight Skill
- Did the flight structure support execution?
- Were design decisions adequately captured?
- Was the leg breakdown appropriate?

#### Leg Skill
- Did legs provide sufficient implementation guidance?
- Were acceptance criteria verifiable?
- Were edge cases adequately identified?

### Phase 5: Generate Debrief

Persist the flight debrief artifact following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none).

### Phase 6: Convert Small Action Items to Squawks

Review the debrief's follow-up actions. Any that is a single concrete defect or routine servicing item — one item, no design decisions, bounded blast radius, verifiable — should become a squawk rather than a bullet that quietly dies in the debrief.

Offer the candidates to the user:

> "These follow-ups look like squawks rather than debrief notes: {list}. Log them? They'll be tracked with ids and surface in `/mission-control:squawk list` and the daily briefing."

On confirmation, log each via the `/mission-control:squawk` skill (type `defect` or `servicing`, severity usually `routine`), and record the squawk id next to the item in the debrief so the trail stays connected. Leave anything that needs design work as a debrief recommendation — those belong to the next flight or mission.

### Phase 7: Flight Status Transition

Ask the user if the flight should be marked as `completed`. If confirmed, update the flight artifact's status from `landed` to `completed`, and perform any transition-time handling the project's `.flightops/ARTIFACTS.md` defines for that transition (default: none).

### Phase 8: Maintenance Check (sorties only)

`/mission-control:routine-maintenance` runs between missions. A project that runs only sorties never reaches a mission boundary, so nothing would ever suggest it.

Count the sorties completed since the newest maintenance report (at the location `.flightops/ARTIFACTS.md` defines), including this one if it was just marked `completed`. If there are three or more, and no mission has completed since that report, add one line to your closing summary:

> "{N} sorties have completed since the last maintenance inspection, with no mission in between. Consider `/mission-control:routine-maintenance` before the next one."

**Recommend only — never invoke it.** If a mission has completed since that report, the mission boundary is already the natural point for maintenance; say nothing here.

## Guidelines

### Thoroughness Over Speed
- Read files completely, not just skim
- Consider root causes, not just symptoms
- Think about systemic improvements

### Be Specific and Actionable
Avoid vague recommendations. Instead of "improve documentation," say:
- "Add a 'Devcontainer Commands' section to CLAUDE.md documenting the docker exec workflow"

When the debrief surfaces a "we should have caught this with a test" insight (especially behavior that needs real-environment observation — UI flow, multi-component interaction, AI agent behavior), recommend authoring a **behavior test** spec as a follow-up action. See `${SKILL_DIR}/../behavior-test/AUTHORING.md`. The spec gets written during the next planning conversation; the test gets run via `/mission-control:behavior-test {slug}` thereafter.

### Distinguish Severity
- **Critical**: Would have prevented significant rework or failure
- **Important**: Would have meaningfully improved efficiency
- **Minor**: Nice-to-have improvements

### Credit What Worked
Identify effective patterns that should be reinforced or codified.

### Consider the Meta-Level
- Did the mission/flight/leg hierarchy work?
- Were the right artifacts being created?
- Is there friction that could be eliminated?

## Output

Deliverable: the debrief artifact, persisted per the conventions `.flightops/ARTIFACTS.md` defines for it.

After creating the debrief, summarize the top 3-5 most impactful recommendations.
