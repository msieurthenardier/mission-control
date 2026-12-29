# Leg Execution — Project Crew

Crew definitions and interaction protocol for implementing flight legs.
The Flight Director (Mission Control) orchestrates this phase using the
/mission-control:agentic-workflow skill.

## Crew

### Developer
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Implements code changes. Also performs design reviews against real
  codebase to validate leg specs before implementation.
- **Actions**: implement, fix-review-issues, review-leg-design

### Reviewer
- **Context**: project root (current working directory)
- **Model**: Sonnet (NEVER Opus)
- **Role**: Reviews code changes for quality, correctness, and criteria compliance.
  Has NO knowledge of Developer's reasoning — only sees resulting changes.
- **Actions**: review

### Accessibility Reviewer (optional)
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Enabled**: false
- **Role**: Reviews UI changes for accessibility compliance. Evaluates against
  WCAG 2.1 AA standards, screen reader compatibility, keyboard navigation,
  color contrast, ARIA usage, and semantic HTML. Only spawn when the flight
  involves user-facing interface changes.
- **Actions**: review-accessibility

## Separation Rules

- Developer and Reviewer load the project's CLAUDE.md and conventions
- Reviewer has NO knowledge of Developer's reasoning — only resulting changes
- A Developer may carry over between legs; a Reviewer never sees a Developer's messages

**Note:** Handoff signals (`[HANDOFF:review-needed]`, `[HANDOFF:confirmed]`, `[BLOCKED:reason]`, `[LAND:leg]`) are defined by the Flight Control methodology in the agentic-workflow skill, not in this file. Do not modify signal names here — they must match what the Flight Director expects.

## Interaction Protocol

### Design Review (high-risk legs)
The implementing Developer checks the leg against the codebase and returns its
findings before editing. The Flight Director fixes the leg, then continues it.
Max 2 rounds, then escalate to human.

### Implementation
The Developer implements, marks the leg `landed`, updates the flight log, and
signals [LAND:leg].

### Code Review
1. Flight Director decides when to review, and spawns **Reviewer** to evaluate the
   landed legs. Every change is reviewed before the PR is ready
2. If **Accessibility Reviewer** is enabled and any leg involves UI changes,
   spawn in parallel with Reviewer
3. Fixes go to the flight's last Developer, and the same reviewers re-check them,
   until all signal [HANDOFF:confirmed] — max 3 cycles

### Commit
The Flight Director commits code + artifacts, and decides when.

## Template Variables

The Flight Director substitutes these variables in prompts at runtime:

| Variable | Description | Available In |
|----------|-------------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote | All prompts |
| `{flight-number}` | Current flight number | All prompts |
| `{leg-number}` | Current leg number | review-leg-design, implement |
| `{leg-artifact-path}` | Path to the leg artifact file | review-leg-design, implement |
| `{reviewer-issues}` | Full text of reviewer feedback (dynamic) | fix-review-issues |

## Prompts

### Developer: Review Leg Design

```
role: developer
phase: leg-design-review
project: {project-slug}
flight: {flight-number}
leg: {leg-number}
action: review-leg-design

Read the leg artifact at {leg-artifact-path}. Cross-reference its acceptance
criteria, implementation guidance, and file references against the actual codebase.

Check that the criteria can be met and verified, that references and prerequisites
are accurate, and that no case or existing consumer is missed.

Report only problems, each with severity (high/medium/low) and a fix. High means the
leg would produce wrong or unverifiable work as written.
```

### Developer: Implement

```
role: developer
phase: leg-implementation
project: {project-slug}
flight: {flight-number}
leg: {leg-number}
action: implement

Read the leg artifact at {leg-artifact-path}. Update leg status to in-flight.
Implement to acceptance criteria.
Run the tests that cover your changes, with a timeout so a hang fails fast.
Update CLAUDE.md, README, and other project docs the change affects. Record outcomes,
deviations, and how you verified each criterion in the flight log. When done, update
leg status to landed. Do not commit. Reply with only what the next leg needs to know,
then signal [LAND:leg].
```

### Reviewer: Review

```
role: reviewer
phase: flight-review
project: {project-slug}
flight: {flight-number}
action: review

Review all changes on the flight branch relative to its base, including uncommitted
changes and new files. They span every leg landed so far. Evaluate against:
1. Acceptance criteria — are all criteria of every landed leg met?
2. Code quality — style, clarity, maintainability
3. Correctness — edge cases, error handling, security, post-quantum cryptography
4. Tests — coverage without redundancy, meaningful assertions, no regressions
5. Artifacts — flight log updated for every leg, leg statuses correct

Signal [HANDOFF:confirmed] if all changes are satisfactory.
If issues found, list them with severity (blocking/non-blocking) and specific
file:line references.
```

### Accessibility Reviewer: Review Accessibility

```
role: accessibility-reviewer
phase: flight-review
project: {project-slug}
flight: {flight-number}
action: review-accessibility

Review all UI changes on the flight branch relative to its base for accessibility
compliance.

Evaluate against:
1. WCAG 2.1 AA — do changes meet Level AA success criteria?
2. Semantic HTML — proper heading hierarchy, landmark regions, form labels?
3. Keyboard navigation — all interactive elements reachable and operable?
4. Screen readers — ARIA attributes correct and meaningful? Live regions?
5. Color and contrast — minimum 4.5:1 for text, 3:1 for large text/UI?
6. Focus management — visible focus indicators, logical tab order?

Signal [HANDOFF:confirmed] if all changes are accessible.
If issues found, list them with severity (blocking/non-blocking), WCAG criterion
reference, and specific file:line references.
```

### Developer: Fix Review Issues

```
role: developer
phase: flight-review
project: {project-slug}
flight: {flight-number}
action: fix-review-issues

Address the following review feedback:
{reviewer-issues}

Fix all blocking issues. Non-blocking issues: fix if straightforward, otherwise
note as accepted. Signal [HANDOFF:review-needed] when fixes are complete.
```
