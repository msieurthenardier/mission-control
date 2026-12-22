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

4. **Start the crew** — spawn both Phase 2 agents now, in one message, in the background. They do their own reading, so nothing below needs to finish first

5. **Load flight documentation** while they run: the mission (for a sortie, its charter), the flight, all legs, and the complete flight log. Skip anything already in context from running the flight

6. **Spot-check the implementation** — the crew agents read the code. Open source files only where the log or a crew finding needs settling

### Phase 2: Crew Debrief Interviews

Read `.flightops/agent-crews/flight-debrief.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/flight-debrief.md`).

**Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Phase file `flight-debrief.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

Spawn both agents in the same message, in the project context (Task tool, `subagent_type: "general-purpose"`). Neither needs the other's output. Tell each to report in under 400 words (test metrics excluded), giving only findings that would change a future flight and omitting empty headings.

- **Developer** — the "Debrief Interview" prompt from the crew file. Also instruct it directly to: run the full test suite once, capture per-suite wall-clock timing, pass/fail counts (with names of any failing tests), skipped/ignored counts, and any flakes observed on the run; then compare against the metrics in prior flight debriefs, naming suites, quoting deltas, and proposing likely causes when visible from this flight's changes. Note any tests this flight made redundant.
- **Architect** — the "Debrief Design Review" prompt from the crew file.

#### Human Interview
If the flight log leaves a gap that only the human can fill, ask at most 3 questions about specific log entries, in one message, while the crew agents are still running. Otherwise skip this.

### Phase 3: Deep Analysis

Synthesize the crew reports, human input, and flight documents into the sections the project's debrief format defines. Record what a future flight would do differently; leave a section at one line when there is nothing to say.

For a sortie, also record met / not met with a note for each of the charter's success criteria, wherever the project's flight debrief format keeps its outcome assessment.

#### Test Metrics
The Developer has already run the suite and compared it with prior debriefs; do not run it again. Record its numbers and any meaningful change (slowdowns, new failures, growing skip lists, recurring flakes) in the debrief: later flight planning and maintenance inspections read them.

### Phase 4: Skill Effectiveness Analysis

Evaluate whether the Flight Control skills (the mission-control plugin) could be improved.

**This phase records; it does not report, and it does not judge.** One flight cannot tell a methodology defect from one awkward afternoon. What it can do is leave a good record.

That record is read twice: by `/mission-control:mission-debrief`, which counts recurrence across the mission (a sortie has no mission debrief, so its record goes straight to the sweep), and much later by `/mission-control:service-report`, which the operator runs when they choose — typically after several missions — to sweep every debrief in the project for observations that turned out to be long-running patterns. A vague entry here is invisible to both.

So be concrete even when the observation feels minor, and especially then. For each one, note what the skill did, what was expected instead, what it cost — rework, a re-run, a wrong artifact, a missed gate — which skill and phase it happened in, and the **installed plugin version** (read `.claude-plugin/plugin.json` from the installed plugin, or take it from `claude plugin list`). The version is what later tells a sweep whether a difficulty survived a release, and it cannot be recovered afterwards.

Record these where the project's flight debrief artifact keeps methodology observations. Two years of debriefs are only as useful as the worst-written entry in them.

Cover whichever Flight Control skills this flight actually exercised, including execution and review, and write "none" if nothing got in the way. Do not manufacture observations.

**Sorties only**: say whether a sortie was the right vehicle, concretely if the work behaved like a squawk (no real design decisions) or like a mission (a second decision cluster surfaced, the legs outgrew the soft limit, or the charter kept being reinterpreted).

### Phase 5: Generate Debrief

Persist the flight debrief artifact following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none).

### Phase 6: Convert Small Action Items to Squawks

Review the debrief's follow-up actions. Any that is a single concrete defect or routine servicing item — one item, no design decisions, bounded blast radius, verifiable — should become a squawk rather than a bullet that quietly dies in the debrief.

Ask the user once, covering both this and Phase 7:

> "These follow-ups look like squawks: {list}. Log them? And may I mark the flight `completed`?"

On confirmation, log them in one pass via the `/mission-control:squawk` skill (type `defect` or `servicing`, severity usually `routine`). The debrief already holds the report and evidence, so skip that skill's interview and its offer to complete them now. Record each squawk id next to its item in the debrief. Leave anything that needs design work as a debrief recommendation.

### Phase 7: Flight Status Transition

If the user confirmed completion, update the flight artifact's status from `landed` to `completed`, and perform any transition-time handling the project's `.flightops/ARTIFACTS.md` defines for that transition (default: none).

### Phase 8: Maintenance Check (sorties only)

`/mission-control:routine-maintenance` runs between missions. A project that runs only sorties never reaches a mission boundary, so nothing would ever suggest it.

Count the sorties completed since the newest maintenance report (at the location `.flightops/ARTIFACTS.md` defines), including this one if it was just marked `completed`. If there are three or more, and no mission has completed since that report, add one line to your closing summary:

> "{N} sorties have completed since the last maintenance inspection, with no mission in between. Consider `/mission-control:routine-maintenance` before the next one."

**Recommend only — never invoke it.** If a mission has completed since that report, the mission boundary is already the natural point for maintenance; say nothing here.

## Guidelines

When the debrief surfaces a "we should have caught this with a test" insight that needs real-environment observation (UI flow, multi-component interaction, AI agent behavior), recommend authoring a **behavior test** spec as a follow-up action. See `${SKILL_DIR}/../behavior-test/AUTHORING.md`. The spec gets written during the next planning conversation.

## Output

Deliverable: the debrief artifact, persisted per the conventions `.flightops/ARTIFACTS.md` defines for it.

After creating the debrief, summarize the top 3-5 most impactful recommendations.
