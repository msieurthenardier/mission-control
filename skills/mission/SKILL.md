---
name: mission
description: Create outcome-driven missions through research and user interview. Use when starting a new project, feature, or initiative that needs planning.
---

# Mission Creation

Create a new mission through research and collaborative discovery.

**This skill produces documentation only.** Create and update Flight Control artifacts; never modify source files in the project.

## Workflow

### Phase 1: Research

1. **Read `.flightops/ARTIFACTS.md`** for how this project handles each artifact — its storage location, format, and any actions the project defines at create and transition time (e.g., transitioning a ticket, posting a notification). **If missing**: STOP and tell the user to run `/mission-control:init-project` first
2. **Research the codebase, project docs, and existing missions** in parallel, as deep as the outcome needs. Search external sources only where the mission depends on one

### Phases 2-3: Interview

Ask everything in one message: a brief summary of what you learned, an open invitation for the user's goals, concerns, and scope preferences, and only the specific questions that research and the user's request left unanswered. Follow up only where an answer opens a real gap.

Cover outcomes rather than tasks, stakeholders, constraints and what is out of scope, success criteria, and environment requirements. Also:

- **Sizing** — if the work is already clearly sortie-sized (see Mission Sizing), offer `/mission-control:sortie` in this message. The user decides; proceed with the mission if they prefer it.
- **Success criteria** name capabilities, not tools or technologies, so flights stay free to choose the implementation.
- **Behavior tests** — flag any criterion that's only observable against the real environment as behavior-test-backed, so the flight that owns it plans the spec.
- **Alignment flight** — ask whether they want an optional one at the end: an interactive vibe coding session for hands-on adjustments. If so, list it in the breakdown, marked optional.

### Phase 4: Draft

Persist the mission artifact following the conventions `.flightops/ARTIFACTS.md` defines for it, then perform any create-time handling it defines for that artifact (e.g., opening a ticket, posting a notification; default: none).

### Phase 4b: Technical Viability Check

**Skip this phase for a single-flight mission**, unless its feasibility is in real doubt: that flight gets its own Architect design review against the same codebase.

Read `.flightops/agent-crews/mission-design.md` for crew definitions and prompts (fall back to defaults at `${SKILL_DIR}/../init-project/defaults/agent-crews/mission-design.md`).

**Validate structure**: The phase file MUST contain `## Crew`, `## Interaction Protocol`, and `## Prompts` sections with fenced code blocks. If the file exists but is malformed, STOP and tell the user: "Phase file `mission-design.md` is missing required sections. Either fix it manually or re-run `/mission-control:init-project` to reset to defaults."

**Crew models**: spawn each crew agent with the model the crew file assigns to its role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

Spawn an **Architect agent** in the background, in the project context (Agent tool, `subagent_type: "general-purpose"`), with the "Validate Mission" prompt from the mission-design phase file's Prompts section and the mission artifact's path. Move to Phase 5 without waiting for it.

### Phase 5: Iterate

1. Present the whole draft in one message, saying so if the viability check is still running. Point out the flight breakdown and anything that needs a decision
2. When the assessment arrives, update the artifact and tell the user only what changed, plus any caveats. If it is not feasible, agree a new scope or approach with them
3. Refine until the user explicitly approves. This is the single sign-off, and it comes after the assessment (when one was run) is in
4. On approval, set the mission status to `active`, performing any transition-time handling ARTIFACTS.md defines

## Guidelines

### Mission Sizing

A mission is one meaningful outcome stakeholders recognize, with clear, verifiable success criteria. It typically spawns 1-3 flights; default to fewer, larger ones.

- **Add a flight boundary only at a seam that needs its own planning conversation**: an independent cluster of design decisions, a risky hard-to-reverse step (schema migration, interface break, production cutover), or a point where the human needs to see results before committing to a direction. Volume alone never justifies one
- **Do NOT split by layer or task type** — schema, backend, UI, and tests for one capability belong in one flight
- **Too large**: bundles multiple independent outcomes, or success criteria are vague or numerous (>10)
- **Sortie-sized**: one self-contained outcome with a single cluster of design decisions, not part of a larger initiative, fitting one flight. Offer `/mission-control:sortie` instead. A single-flight mission is still right when the outcome needs stakeholder framing, several success-criteria conversations, or room to add flights later
