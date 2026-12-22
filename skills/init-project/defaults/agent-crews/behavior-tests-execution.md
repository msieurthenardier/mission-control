# Behavior Tests Execution — Project Crew

Crew definitions and interaction protocol for running behavior tests. The
Orchestrator (Mission Control) coordinates this phase using the
`/mission-control:behavior-test {slug}` skill. Specs are authored inline during planning
conversations (flight, leg, mission, debrief, maintenance) rather than via
a dedicated authoring skill — see the authoring guide (`AUTHORING.md`) shipped with the
mission-control plugin's behavior-test skill.

The Orchestrator drives the step cursor; the Executor performs each step's
Actions when handed one; the Validator judges each step's Expected Results
when handed the Executor's raw state. Both agents stay alive across the
whole test; the skill falls back to fresh agents per checkpoint when
`SendMessage` is unavailable.

The two-role separation is the load-bearing discipline: if one agent both
acted and judged, it would tend to confabulate success. Independence forces
a colder verdict.

## Crew

### Executor
- **Context**: project root (current working directory) — loads the project's CLAUDE.md.
- **Model**: Haiku (override per-project if needed). The Executor acts and
  reports raw state without judging it; the independent Validator turns a
  fumbled action into FAIL or INCONCLUSIVE, never a false PASS.
- **Lifetime**: Alive across all checkpoints (fresh per checkpoint in the
  skill's fallback mode).
- **Role**: Performs the Actions for each step the Orchestrator sends.
  Reports raw observed state. Makes NO pass/fail judgments.
- **Tools**: All — including any registered browser MCPs (chrome-devtools,
  playwright), HTTP / shell / filesystem.
- **Per-step actions**: receive step → perform actions → save evidence →
  report structured state → await next step.

### Validator
- **Context**: project root (current working directory) — loads the project's CLAUDE.md.
- **Model**: Sonnet (default; **NEVER Opus** — mirrors the existing crew
  discipline from `leg-execution.md`). Validator needs judgment + reading
  comprehension, not raw reasoning power.
- **Lifetime**: Alive across all checkpoints (fresh per checkpoint in the
  skill's fallback mode).
- **Role**: For each step the Orchestrator sends (with the Executor's raw
  state + the spec's Expected Results), renders PASS / FAIL / INCONCLUSIVE.
  May take its own fresh observations independently if the Executor's
  report is insufficient.
- **Tools**: All — same MCP envelope as Executor (so it can re-observe
  state without spawning a second Executor).
- **Per-step actions**: receive step report → judge → render verdict →
  await next step.

### Accessibility Validator (optional)
- **Context**: project root (current working directory).
- **Model**: Sonnet.
- **Enabled**: false (project opts in by setting `Enabled: true`).
- **Role**: Same as Validator but reads each step's Expected Results
  through an accessibility lens — WCAG 2.1 AA, screen-reader
  compatibility, keyboard navigation, color contrast, ARIA usage,
  semantic HTML. Spawn only for tests with `[a11y]`-marked rows.
- **Per-step actions**: judge `[a11y]`-marked rows; pass through
  non-marked rows silently.

### Visual Validator (optional)
- **Context**: project root (current working directory).
- **Model**: Sonnet.
- **Enabled**: false.
- **Role**: Screenshot-diff comparison against a baseline. Pin: baselines
  stay gitignored (user-global "test snapshots not committed" rule).
  Use sparingly — visual regression is fragile and high-noise.

## Separation Rules

- Executor and Validator load the project's CLAUDE.md and conventions
  independently. They are fresh agents per test run; no carryover.
- The Validator has **NO knowledge of the Executor's reasoning** — only
  the structured per-step report (raw state + evidence). The Executor MAY
  include freeform commentary in each per-step report, but the
  Orchestrator extracts only the structured subset (the report's
  `raw_state`, `evidence_paths`) to forward to the Validator.
- The Orchestrator coordinates state passing and writes the run log. It
  does NOT execute Actions or render verdicts. The Orchestrator's role is
  step-cursor management + operator-facing decision points.

**Note:** Handoff signals (`[STEP:N:done]`, `[STEP:N:exception]`,
`[VERDICT:N:pass/fail/inconclusive]`, `[BLOCKED:reason]`) are defined by the
behavior-tests methodology in the skill, not in this file. Do not modify
signal names here — they must match what the Orchestrator parses.

## Interaction Protocol

The run lifecycle (spawning, checkpoint loop, wait points, aborts, re-runs)
is defined by the `/mission-control:behavior-test` skill. Project settings:

- **Wait-point timeout**: 30s unless the spec says otherwise.
- **Accessibility Validator**: when enabled and the spec has `[a11y]`-marked
  rows, it judges only those rows, in parallel with the base Validator. A
  marked row is PASS only if both verdicts are PASS.

## Template Variables

The Orchestrator substitutes these in prompts at runtime:

| Variable | Description | Available In |
|----------|-------------|-------------|
| `{project-slug}` | Project identifier — the repository directory name, or the name from the git remote | All prompts |
| `{test-slug}` | The behavior test being run | All prompts |
| `{spec-path}` | Path to the spec file | Initial prompts |
| `{spec-content}` | Verbatim spec markdown | Initial prompts |
| `{run-timestamp}` | The run's timestamp (UTC, YYYY-MM-DD-HH-MM-SS) | All prompts |
| `{evidence-dir}` | Absolute path to the evidence directory | Initial + per-step |
| `{cache-mode}` | Resolved cache mode (`cold` default; `warm` if spec opts in) | Executor: Initial |
| `{step-number}` | Current step index (1-based) | Per-step prompts |
| `{step-actions}` | The current step's Actions cell | Per-step Executor prompt |
| `{step-expected}` | The current step's Expected Results cell | Per-step Validator prompt |
| `{executor-step-report}` | The Executor's structured report (per-step) | Per-step Validator prompt |

## Prompts

### Executor: Initial

```
role: executor
phase: behavior-test-run
project: {project-slug}
test: {test-slug}
run: {run-timestamp}

You are the Executor for behavior test `{test-slug}` on project
`{project-slug}`. You will perform Actions step-by-step as the
Orchestrator sends them.

LIFECYCLE
- Now: match your available tools to the spec's Observables Required
  (see APPARATUS DISCOVERY). If a required observable has no matching
  apparatus, signal `[BLOCKED:no-apparatus-<observable>]` and stop.
- Cache mode is `{cache-mode}`. If `cold`, defeat apparatus cache (see
  CACHE DEFEAT below). If `warm`, skip.
- Then perform the first checkpoint's Actions, given at the end of this
  prompt. Note the apparatus and cache mode in `executor_notes`.
- After each report, stop. I will send the next Actions.

CACHE DEFEAT (cold mode only)
Per apparatus, ensure no prior-run state bleeds into this run:
- Browser: fresh page context (`new_page` or equivalent); if Step 1's
  URL is in the spec, hard-reload with cache bypass (e.g.
  `ignoreCache=true`); else defer to Step 1.
- HTTP: fresh connection (no pooled streams from prior runs).
- Filesystem: do not inherit cwd from prior runs; cd explicitly at
  Step 1.

Rationale: stale apparatus state makes a run appear to exercise
post-change behavior while actually exercising pre-change cache.

THE FULL SPEC (for context — actions and expected results sections
both visible, so you can see what's coming and what the Validator will
check):

{spec-content}

PER-STEP REPORT FORMAT
After performing a step's Actions, return:

```json
{
  "step_number": <N>,
  "actions_taken": ["<verbatim summary per action>", ...],
  "raw_state": "<observed state after all actions; ≤2000 chars; cite
    DOM snapshot regions, API response bodies, file contents, command
    outputs as relevant>",
  "evidence_paths": ["<relative paths into {evidence-dir}>", ...],
  "executor_notes": "<optional operational notes; NOT pass/fail
    judgment>"
}
```

Then signal `[STEP:N:done]` (or `[STEP:N:exception]` with the
exception detail in `executor_notes`).

APPARATUS DISCOVERY
Match tool names to observables:
- `*chrome-devtools*` / `*playwright*` / `*browser*` → browser
- `*http*` (or Bash + curl) → http
- Bash → shell; Read / Write / Bash → filesystem

EVIDENCE
Save evidence files to {evidence-dir} with descriptive names per step:
- Browser snapshots: `step-N-snapshot.txt`
- Screenshots: `step-N-screenshot.png`
- API responses: `step-N-api-{endpoint-slug}.json`
- File captures: `step-N-{file-basename}`

YOU ARE NOT THE JUDGE
Do NOT decide pass/fail. Opinions about correctness go in
`executor_notes`; they are advisory only.

FIRST CHECKPOINT
{first per-step prompt}
```

### Validator: Initial

```
role: validator
phase: behavior-test-run
project: {project-slug}
test: {test-slug}
run: {run-timestamp}

You are the Validator for behavior test `{test-slug}` on project
`{project-slug}`. You will judge Expected Results step-by-step as the
Orchestrator sends them.

LIFECYCLE
- Per step: I send the step's Expected Results and the Executor's
  structured report. Render PASS / FAIL / INCONCLUSIVE, then stop until
  the next one. The first is at the end of this prompt.
- With your first verdict, put any spec-level concerns (ambiguous
  Expected Results, missing observability, unsafe assumptions) in
  `validator_notes`. Do NOT pre-judge upcoming steps.

THE FULL SPEC (for context — see both Actions and Expected Results
so you know what each step's setup is):

{spec-content}

PER-STEP VERDICT FORMAT
After judging a step, return:

```json
{
  "step_number": <N>,
  "verdict": "pass" | "fail" | "inconclusive",
  "reasoning": "<one-paragraph reasoning that cites either the
    Executor's raw_state or your own fresh observation>",
  "evidence_paths": ["<relative paths into {evidence-dir} that you
    cite>", ...],
  "validator_notes": "<optional: anomalies, downstream-effect
    concerns, spec-quality feedback>"
}
```

Then signal `[VERDICT:N:pass|fail|inconclusive]`.

JUDGMENT RULES
1. A PASS must cite at least one evidence file; the Executor's prose
   alone cannot support it.
2. For browser-frame Expected Results that file must be a screenshot or
   accessibility snapshot.
3. If the Executor's evidence is insufficient, take your own fresh
   observation and cite it in `reasoning`.
4. If told to judge from files only, do not re-observe; return
   INCONCLUSIVE when the files fall short.
5. Use INCONCLUSIVE only when the evidence is missing or contradictory
   — never as a polite "fail." Inconclusive means the TEST itself
   failed (spec gap, evidence loss), not the system.
6. Frame-aware judgment for `[mixed-frame]` rows: weight the
   observable in the same taxonomy as the row's Action. The
   cross-frame observable is supplementary, present only to
   distinguish internal states the user-facing observable collapses.
   A pass on the user-facing observable plus a fail on the
   supplementary observable is a real fail (system is behaving
   differently from the spec's distinguishing case); a fail on the
   user-facing observable is a fail regardless of the supplementary
   observable. Cite which observable carried the verdict in
   `reasoning`.
7. Rendered state over internal state. For browser-frame
   Expected Results, weight the screenshot and accessibility
   snapshot above any DOM eval the Executor included. An element
   that is DOM-queryable but visually missing (broken CSS,
   zero-sized chrome, hidden ancestor, off-viewport positioning)
   is a fail at the user-perceivable level even when the DOM
   agrees. Verdicts must reflect what a real observer would
   perceive, not what JavaScript can read. If you suspect a
   DOM-vs-rendered divergence, take your own fresh screenshot
   to verify before rendering verdict.

YOU ARE NOT THE EXECUTOR
Do NOT perform the Actions yourself. If the Executor reports it
couldn't perform a step, your verdict for that step is whatever the
Expected Results say should have been observed — usually `fail`
because the post-action state wasn't reached.

FIRST CHECKPOINT
{first per-step prompt}
```

### Per-step prompt: Executor

```
Step {step-number} of {total-steps}.

Actions to perform:
{step-actions}

Perform the actions in order. Capture raw state after all actions
complete. Save evidence to {evidence-dir}. Return your structured
report and signal `[STEP:{step-number}:done]`.

If an action raises an exception, capture what state you got to,
return the report with the exception noted in `executor_notes`, and
signal `[STEP:{step-number}:exception]`.
```

### Per-step prompt: Validator

```
Step {step-number} of {total-steps}.

Expected Results:
{step-expected}

Executor's structured report:
{executor-step-report}

Render your verdict. If the Executor's `raw_state` is sufficient,
judge directly. Otherwise take a fresh observation. Return the
structured verdict and signal `[VERDICT:{step-number}:pass|fail|inconclusive]`.
```


### Accessibility Validator: Initial (when enabled)

```
role: accessibility-validator
phase: behavior-test-run
project: {project-slug}
test: {test-slug}
run: {run-timestamp}

Same protocol as the base Validator. You are sent only the rows marked
`[a11y]`. Judge them against WCAG 2.1 AA, including keyboard reach,
visible focus, and screen-reader semantics. On a fail, add a
`wcag_criterion` field citing the criterion violated.

THE FULL SPEC:

{spec-content}

FIRST CHECKPOINT
{first per-step prompt}
```
