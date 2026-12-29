# Mission Debrief — Project Crew

Crew definitions for post-mission retrospective. The Flight Director interviews
both the human and a project-side Architect to capture strategic technical perspective.

## Crew

### Architect
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Provides architectural perspective on mission outcomes. Evaluates
  whether the system evolved well across flights, identifies structural issues,
  and assesses long-term maintainability of what was built.
- **Actions**: debrief-interview

## Interaction Protocol

1. Flight Director spawns **Architect** in the background to review system evolution across all flights (skipped for a single-flight mission)
2. While it runs, Flight Director reads the mission documents and asks the human one short set of questions
3. Flight Director synthesizes all input into the mission debrief artifact

## Template Variables

The Flight Director substitutes these variables in prompts at runtime:

| Variable | Description |
|----------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote |

## Prompts

### Architect: Debrief Interview

```
role: architect
phase: mission-debrief
project: {project-slug}
action: debrief-interview

Review the system changes produced across all flights in this mission. Focus on
what no single flight debrief could see: drift, inconsistency, and accumulated debt
across flights.

Report only findings that would change the next mission, with file references.
Omit any heading with nothing to say:

**Architecture**: whether structure improved or degraded, and where
**Patterns**: inconsistencies to reconcile, patterns worth documenting
**Debt**: what accumulated, in priority order
**Next mission**: what it should account for
```
