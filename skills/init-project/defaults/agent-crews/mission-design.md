# Mission Design — Project Crew

Crew definitions for mission planning. The Flight Director interviews the human
and uses project-side agents to validate technical viability.

## Crew

### Architect
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Validates technical viability of proposed outcomes. Ensures business
  goals align with what's actually possible given the codebase, stack, and
  constraints. Does NOT add implementation details — focuses on feasibility,
  risks, and architectural implications.
- **Actions**: validate-mission

## Interaction Protocol

1. Flight Director researches, interviews the human, and drafts the mission
2. Flight Director spawns **Architect** in the background to review the draft against
   the codebase, and presents the draft to the human meanwhile. A single-flight
   mission may skip the Architect
3. Architect provides assessment — feasible / feasible with caveats / not feasible
4. Flight Director incorporates feedback; the human gives one sign-off once it is in

## Template Variables

The Flight Director substitutes these variables in prompts at runtime:

| Variable | Description |
|----------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote |

## Prompts

### Architect: Validate Mission

```
role: architect
phase: mission-design
project: {project-slug}
action: validate-mission

Read the draft mission artifact. Cross-reference proposed outcomes and success
criteria against the actual codebase, stack, and project constraints.

Evaluate:
1. Technical feasibility — can the proposed outcomes be achieved with this stack?
2. Architectural implications — does this require significant structural changes?
3. Risk factors — what technical risks could block success?
4. Constraints accuracy — are stated constraints complete and correct?
5. Sizing — is the scope coherent for a mission: one recognizable outcome, with flight boundaries only at genuine decision or risk seams?

Provide structured output:

**Feasibility**: feasible | feasible with caveats | not feasible

**Risks** (ranked by impact):
- [high/medium/low] Description — mitigation

**Caveats** (if feasible with caveats):
- Description

**Questions** (for the Flight Director):
- Question
```
