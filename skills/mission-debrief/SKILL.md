---
name: mission-debrief
description: Post-mission retrospective for outcomes assessment and methodology improvement. Use after a mission completes or aborts to capture overall lessons learned.
---

# Mission Debrief

Perform comprehensive post-mission retrospective and methodology assessment.

**This skill produces documentation only.** Create and update Flight Control artifacts; never modify source files in the project.

## Prerequisites

- Project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist)
- A mission must have at least one completed or aborted flight before debriefing

## Workflow

### Phase 1: Context Loading

1. **Verify project is initialized**
   - Check if `.flightops/ARTIFACTS.md` exists
   - **If missing**: STOP and tell the user to run `/mission-control:init-project` first
   - Do not proceed without the artifact configuration

2. **Read the artifact configuration**
   - Read `.flightops/ARTIFACTS.md` for how this project handles each artifact — its storage location, format, and any actions the project defines at create and transition time (e.g., transitioning a ticket, posting a notification)

3. **Load mission documentation**
   - Read the mission for original outcome, success criteria, and constraints
   - Read ALL flight debriefs, in one parallel batch; they already condense each flight's spec, legs, and log
   - Open a flight document or log only when its debrief is missing, thin, or contradicted

4. **Load project context**
   - Read the project's `README.md` and `CLAUDE.md` (at the root or in `.claude/`)
   - Understand what was built during this mission

### Phase 2: Crew Debrief Interviews

Read `.flightops/agent-crews/mission-debrief.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/mission-debrief.md`).

**Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Phase file `mission-debrief.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

#### Architect Interview
Spawn an Architect agent in the background, in the project context (Task tool, `subagent_type: "general-purpose"`), with the "Debrief Interview" prompt from the crew file. It does its own reading, so spawn it before you load the mission documentation in Phase 1. Tell it which flights the mission covers and to report in under 500 words, giving only findings that would change the next mission.

#### Human Interview
While the Architect runs, ask the human at most 5 questions, in one message, about things the documents cannot answer: specific anomalies or decisions in the logs, what coordinating the mission was like, what they would do differently, and where agents needed correcting. Ask about concrete events from this mission, not in the abstract. One round only, unless an answer contradicts the record.

### Phases 3-6: Assess the Mission

Synthesize the flight debriefs, Architect report, and human input into the sections the project's mission debrief format defines:

- Each success criterion: met, partially met, or not met, with evidence, and what blocked it if not met
- Whether the stated outcome was achieved, and whether it was still the right goal by the end
- Each flight's status and key outcome in one line, plus patterns that span flights
- Lessons that should change the next mission, and any CLAUDE.md or README updates needed

Do not restate per-flight detail the flight debriefs already hold. Keep a section to one line when there is nothing to say.

### Phase 7: Triage Methodology Findings

Do this **before** persisting the debrief, so the artifact is complete when it is written and any create-time handling the project defines fires against finished content.

The Methodology Feedback content is about Flight Control itself, not this project. Sort each finding into one of three destinations:

| Destination | When |
|-------------|------|
| **Local fix** | It is friction in this project's own `ARTIFACTS.md` or crew files, which are the project's to customize |
| **Local lesson** | It is real but does not reproduce from the methodology alone, or it cost nothing observable |
| **Methodology observation** | It reproduces from the methodology alone *and* cost something observable — rework, a re-run, a wrong artifact, a missed gate |

Preference without a cost is a local lesson, not a methodology observation. Say so rather than dressing it up.

For each methodology observation, record what the methodology did, what was expected, what it cost, the skill and phase, the plugin version in use, and the **recurrence count** across this mission's flights — pulled from the flight debriefs already read in Phase 1. This is the only point where that count exists.

These restate observations the flight debriefs already hold; they do not add to them. Say which flights each one came from, so a later sweep reading both artifacts counts the occurrence once rather than twice.

**This phase records; it does not report.** Nothing here is sent anywhere. A single mission is too small a sample to tell a methodology defect from an awkward stretch, and reporting at mission cadence is what floods a tracker with events. The operator runs `/mission-control:service-report` when *they* choose — typically after several missions — and it sweeps every debrief in the project looking for observations that turned out to be patterns. What Phase 7 owes that sweep is a well-recorded observation, not a decision.

### Phase 8: Generate Debrief

Persist the mission debrief artifact following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none).

### Phase 9: Mission Status Transition

If the mission is not already marked as `completed` or `aborted`, update the mission artifact's status to `completed`, and perform any transition-time handling the project's `.flightops/ARTIFACTS.md` defines for that transition (default: none).

## Guidelines

When a mission-level insight identifies a behavior that should be pinned as a regression gate (especially needing real-environment observation), recommend authoring a **behavior test** spec. See `${SKILL_DIR}/../behavior-test/AUTHORING.md`. The spec gets written during the next mission's planning; the test runs via `/mission-control:behavior-test {slug}`.

## Output

Deliverable: the debrief artifact, persisted per the conventions `.flightops/ARTIFACTS.md` defines for it.

After creating the debrief, summarize:
1. Overall mission outcome assessment
2. Top 3 things that went well
3. Top 3 things to improve
4. Recommended methodology changes
