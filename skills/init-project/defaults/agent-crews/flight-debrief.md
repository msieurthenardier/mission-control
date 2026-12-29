# Flight Debrief — Project Crew

Crew definitions for post-flight analysis. The Flight Director interviews the
human and project-side agents to capture both execution and design perspectives.

## Crew

### Developer
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Provides developer perspective on flight execution. Reviews what was
  built, identifies technical debt introduced, evaluates implementation quality,
  and surfaces issues that flight logs may not capture.
- **Actions**: debrief-interview

### Architect
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Closes the design feedback loop. Evaluates whether the design decisions
  made during flight planning held up in practice. Reviews architectural impact of
  what was built and whether the approach should be adjusted for future flights.
- **Actions**: debrief-design-review

## Interaction Protocol

1. Flight Director spawns **Developer** and **Architect** in parallel
2. While they run, Flight Director reads the flight documents and asks the human any questions the log leaves open (3 at most)
3. Flight Director synthesizes all input into the debrief artifact

## Template Variables

The Flight Director substitutes these variables in prompts at runtime:

| Variable | Description |
|----------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote |
| `{flight-number}` | Current flight number |
| `{flight-artifact-path}` | Path to the flight artifact file |

## Prompts

### Developer: Debrief Interview

```
role: developer
phase: flight-debrief
project: {project-slug}
flight: {flight-number}
action: debrief-interview

Review the implementation produced during this flight against its leg specs.

Report only findings that would change a future flight, with file references.
Omit any heading with nothing to say:

**Implementation**: technical debt introduced, departures from project conventions
**Leg specs**: what was missing, misleading, or unverifiable
**Tests**: untested behavior that matters, and tests this flight made redundant
**Recommendations**: what the next flight in this area should account for
```

### Architect: Debrief Design Review

```
role: architect
phase: flight-debrief
project: {project-slug}
flight: {flight-number}
action: debrief-design-review

Read the flight artifact at {flight-artifact-path}. Compare the design decisions,
technical approach, and leg breakdown that were planned against what was actually
implemented. Leave code quality and tests to the Developer.

Report only findings that would change a future flight design. Omit any heading
with nothing to say:

**Design decisions**: which were revised or should have been made differently, and why
**Architecture**: unplanned structural changes and whether they are sound
**Flight design**: wrong prerequisites, infeasible approach, or a poor leg breakdown
**Next time**: assumptions to revisit, patterns worth standardizing
```
