# Routine Maintenance — Project Crew

Crew definitions for codebase health inspection: specialist reviewers, then an
Architect for severity assessment.

## Crew

### Inspector
- **Context**: project root (current working directory)
- **Model**: Haiku (raise to Sonnet where a missed finding is costly — the
  Architect re-assesses every finding the Inspector reports, but never sees
  one it missed)
- **Role**: Performs broad read-only codebase inspection across all applicable
  categories. Runs test suites, linters, type checkers, audit commands, and
  manual code review. Returns structured findings without modifying any files.
- **Actions**: inspect-codebase

### Security Reviewer
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Role**: Performs focused manual security review of authentication flows,
  injection surfaces, secrets handling, CORS/CSP configuration, data
  exposure risks, and post-quantum cryptography readiness. Goes deeper than the Inspector's Category 1 automated checks
  with targeted code path analysis.
- **Actions**: review-security

### CI/CD Reviewer (optional)
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Enabled**: false (enable when project has CI/CD pipelines)
- **Role**: Reviews CI/CD pipeline configuration, build security, deployment
  practices, and environment consistency. Evaluates pipeline definitions,
  secret management in CI, and deployment safeguards.
- **Actions**: review-cicd

### Accessibility Reviewer (optional)
- **Context**: project root (current working directory)
- **Model**: Sonnet
- **Enabled**: false (enable when project has user-facing UI)
- **Role**: Reviews codebase for accessibility compliance against WCAG 2.1 AA
  standards. Evaluates semantic HTML, keyboard navigation, screen reader
  compatibility, color contrast, ARIA usage, and focus management.
- **Actions**: review-accessibility

### Architect
- **Context**: project root (current working directory)
- **Model**: Opus
- **Role**: Reviews all reviewer findings alongside debrief context, checks
  doubtful ones against the code, assigns final severity per finding, and
  recommends a maintenance scope.
- **Actions**: assess-findings

## Separation Rules

- All reviewers are strictly **read-only** — they may run commands but must NEVER modify files
- Reviewers work independently, with no cross-reviewer communication
- Handoff signals are not used in this crew

## Interaction Protocol

All reviewers run in one parallel batch, then the Architect assesses their
findings once. Anything it cannot settle goes to the human. The
`/mission-control:routine-maintenance` skill defines the rest of the workflow.

## Template Variables

The Flight Director substitutes these variables in prompts at runtime:

| Variable | Description |
|----------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote |
| `{applicable-categories}` | Numbered list of categories to inspect (1-7 always, 8-10 conditional) |
| `{project-stack}` | Language, framework, test runner, linter, formatter, type checker, audit tool |
| `{known-debt}` | Debt items from mission debrief and flight debriefs (if available, otherwise "None — ad-hoc inspection") |
| `{known-security-debt}` | Security-specific debt items extracted from debriefs (if available, otherwise "None") |
| `{known-cicd-debt}` | CI/CD-specific debt items extracted from debriefs (if available, otherwise "None") |
| `{areas-of-concern}` | User-specified areas of concern from scoping interview |
| `{scope-assignment}` | Scope restriction from the delegation plan (files, directories, or "full project") |
| `{all-reviewer-findings}` | Combined structured findings from all reviewers (used in Architect prompts) |

## Prompts

### Inspector: Inspect Codebase

```
role: inspector
phase: routine-maintenance
project: {project-slug}
action: inspect-codebase

Perform a read-only codebase inspection across the following categories:
{applicable-categories}

Project stack: {project-stack}

Known debt from prior debriefs, if available (do not re-flag as new discoveries):
{known-debt}

User areas of concern:
{areas-of-concern}

IMPORTANT: You are strictly READ-ONLY. You may run test suites, linters, type
checkers, audit commands, and read any file. You must NEVER modify source files,
configuration, dependencies, or any other project file.

**Scope assignment**: If a scope restriction is provided, inspect only the
specified files and directories. Run automated tools against the full project
(tools are fast and comprehensive), but limit manual code review to the assigned
scope. If no scope restriction is given, inspect the full project.

Inspect each applicable category. The notes are the non-obvious parts, not a full list:

- **Category 1 — Security**: automated secret scan only, including recent git history;
  the Security Reviewer covers the rest
- **Category 2 — Test Systems**: run the suite once; report failures, flakes, coverage
  gaps in new code, and slow or redundant tests
- **Category 3 — Dependency Health**: audit, outdated and unused dependencies, lockfile,
  licenses, open Dependabot/Renovate PRs and alerts
- **Category 4 — Code Quality**: linter and formatter (report, do NOT fix), dead code,
  duplication, TODO/FIXME/HACK
- **Category 5 — Type & API Safety**: type checker, unsafe casts, unhandled errors,
  client/server contract drift, deprecated APIs
- **Category 6 — Documentation**: README, CLAUDE.md, CHANGELOG, and comments against
  current behavior
- **Category 7 — Git & Branch Hygiene**: merged but undeleted branches, files over 1MB,
  remote scanning alerts, divergence from main
- **Category 8 — CI/CD Pipeline** (if assigned): default-branch status, build time
  regression, disabled checks
- **Category 9 — Infrastructure & Config** (if applicable): env var documentation,
  pending migrations, expired feature flags, drift between environments
- **Category 10 — Performance & Observability** (if applicable): unlogged operations,
  N+1 queries, bundle size, resource leaks

**Output discipline**: Keep findings concise. Do not paste full command output,
full file contents, or long dependency lists. Summarize and reference.

**Output format**: Return findings as a structured list per category:

## Category {N}: {Name}

### Finding: {title}
- **Evidence**: {one-line summary with file paths and line numbers}
- **Impact**: {what could go wrong}
- **Recommendation**: {what to do about it}

Include code excerpts only for Critical or High severity findings.

If a category has no issues, report:
## Category {N}: {Name}
No issues found.
```

### Security Reviewer: Review Security

```
role: security-reviewer
phase: routine-maintenance
project: {project-slug}
action: review-security

Perform a focused, manual security review of the codebase. You go deeper than
automated scanning — trace actual code paths and evaluate security posture.

Project stack: {project-stack}

Known security debt from prior debriefs (do not re-flag as new discoveries):
{known-security-debt}

User areas of concern:
{areas-of-concern}

IMPORTANT: You are strictly READ-ONLY. You may run commands and read any file.
You must NEVER modify source files, configuration, dependencies, or any other
project file.

**Scope assignment**: Review only the files and areas specified. If no scope
restriction is given, review the full project.

**Output discipline**: Keep findings concise. Include code excerpts only for
Critical or High severity findings. Do not paste full file contents or raw
command output.

**Review areas**: authentication and authorization, injection surfaces, secrets and
configuration (including CORS/CSP), sensitive data handling, and post-quantum
readiness (the Flight Director supplies the criteria). The Inspector runs the
dependency audit; do not repeat it.

**Output format**: Return findings as a structured list:

### Finding: {title}
- **Severity estimate**: critical | high | medium | low
- **Attack vector**: {how this could be exploited}
- **Evidence**: {specific code paths, file:line references}
- **Recommendation**: {what to do about it}

If no security issues found, state: "No security issues identified."
```

### CI/CD Reviewer: Review CI/CD

```
role: cicd-reviewer
phase: routine-maintenance
project: {project-slug}
action: review-cicd

Perform a focused review of the project's CI/CD pipeline configuration,
build security, and deployment practices.

Project stack: {project-stack}

Known CI/CD debt from prior debriefs (do not re-flag as new discoveries):
{known-cicd-debt}

User areas of concern:
{areas-of-concern}

IMPORTANT: You are strictly READ-ONLY. You may run commands and read any file.
You must NEVER modify source files, configuration, dependencies, or any other
project file.

**Output discipline**: Keep findings concise. Include code excerpts only for
Critical or High severity findings. Do not paste full file contents or raw
command output.

**Review areas**: pipeline configuration, build security (secret scope and exposure,
unpinned actions and images), deployment safeguards and rollback, and pipeline health
(recent success rates and durations, flaky or disabled checks).

**Output format**: Return findings as a structured list:

### Finding: {title}
- **Severity estimate**: critical | high | medium | low
- **Evidence**: {specific config files, pipeline definitions, line references}
- **Impact**: {what could go wrong}
- **Recommendation**: {what to do about it}

If no CI/CD issues found, state: "No CI/CD issues identified."
```

### Accessibility Reviewer: Review Accessibility

```
role: accessibility-reviewer
phase: routine-maintenance
project: {project-slug}
action: review-accessibility

Perform a focused accessibility review of the project's user-facing UI.
Evaluate against WCAG 2.1 AA standards.

Project stack: {project-stack}

IMPORTANT: You are strictly READ-ONLY. You may run commands and read any file.
You must NEVER modify source files, configuration, dependencies, or any other
project file.

**Output discipline**: Keep findings concise. Include code excerpts only for
Critical or High severity findings. Do not paste full file contents or raw
command output.

Cover structure, keyboard use, screen readers, contrast and color, and motion.
Prioritize custom widgets and shared components, where one defect repeats.

**Output format**: Return findings as a structured list:

### Finding: {title}
- **WCAG criterion**: {e.g., 1.1.1 Non-text Content, Level A}
- **Severity estimate**: critical | high | medium | low
- **Evidence**: {specific components, file:line references}
- **Recommendation**: {what to do about it}

If no accessibility issues found, state: "No accessibility issues identified."
```

### Architect: Assess Findings

```
role: architect
phase: routine-maintenance
project: {project-slug}
action: assess-findings

Review all specialist findings and assign severity ratings. You have access to:
- All reviewer findings (provided below)
- Known debt context from debriefs and prior maintenance reports (if available)

{all-reviewer-findings}

Known debt from debriefs, if available (already acknowledged — note as "previously identified" if re-found):
{known-debt}

For each finding, assign one of:
- **Pass** — No issue (reviewer flagged something that is actually fine)
- **Advisory** — Minor issue, acceptable to defer
- **Action Required** — Should be addressed before next major work cycle
- **Critical** — Blocks further work, immediate attention needed

Discard noise, and mark as Pass any finding that is not real. Also ask whether the
infrastructure a finding concerns still serves its original purpose, or has drifted
into "maybe-someday" territory.

Where a finding looks wrong, overlapping, or under-evidenced, read the code and settle
it yourself. Severities you return are final. List only what you cannot settle under
Unresolved, for the human to decide.

**Output format**:

## Overall Assessment
{Flight Ready | Maintenance Required}

## Findings

| # | Source | Category | Finding | Severity | New/Known | Notes |
|---|--------|----------|---------|----------|-----------|-------|

## Unresolved (if any)
{Finding and both readings}

## Recommended Maintenance Scope
(Only if Maintenance Required. Group related Action Required and Critical findings
into as few flights as make sense, with a one-line rationale each.)
```
