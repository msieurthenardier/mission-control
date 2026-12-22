---
name: behavior-test
description: Run a behavior test — spawn two live agents (an Executor that performs each step's actions and a Validator that judges each step's expected results), drive them through the spec's step table communicating mid-test so failures surface immediately, then write a run log with evidence. Tests are specs that follow the Witnessed pattern: every action is judged by an independent agent. Verifies system properties through observables (UI state, HTTP responses, shell output, filesystem state) measured via whichever apparatus (MCP, tool) is registered. Invocation: `/mission-control:behavior-test <slug>` to run a test by slug. Specs are authored inline during flight/leg/mission planning — see `AUTHORING.md` sibling file for the authoring guide. Spec format lives in the project's `.flightops/ARTIFACTS.md`.
---

# Behavior Test — Run

This skill **runs** behavior tests. Specs are authored inline during planning conversations (flight, leg, mission, debrief, maintenance) — see [`AUTHORING.md`](./AUTHORING.md) for the authoring guide, which planning skills consult on demand. This skill is purely about execution.

## Concept (brief)

A behavior test is a structured acceptance test for AI-driven systems that needs verification against the real world. The spec is a two-column **Action | Expected Result** table (Zephyr-style) — human-readable, human-performable. The skill runs it with two live agents:

- **Executor** — performs each step's Actions when sent one. Reports raw observed state. Makes no judgments.
- **Validator** — judges each step's Expected Results against the Executor's raw state. Renders PASS / FAIL / INCONCLUSIVE per step.

The Orchestrator (you, loading this skill) drives the cursor, which advances by checkpoint (a step with an Expected Result). Both agents stay alive across the whole test (see Execution Modes for the fallback).

The verification model is called the **Witnessed** pattern: every action is judged by an independent agent. The agent that did the work is never the same agent that decides whether the work was correct.

For the conceptual background (observable + apparatus, testability discipline, Witnessed pattern origin), see `AUTHORING.md`.

## When This Skill Runs

- The operator says "run the X behavior test" or `/mission-control:behavior-test <slug>`.
- A flight has reached a HAT-style leg whose acceptance criterion is a behavior-test spec.
- CI / scheduled execution needs the test for a regression gate (future — not yet implemented in this skill).

## Prerequisites

- The project must be initialized with `/mission-control:init-project` (`.flightops/ARTIFACTS.md` must exist).
- A behavior-test spec must exist at the project's configured behavior-test directory (default `tests/behavior/<slug>.md`).
- The Orchestrator must have the `Agent` tool to spawn sub-agents.
- The apparatus needed for the spec's Observables Required section must be registered as MCPs (or available natively via Bash / Read / Write). The Executor scans at session start and aborts if any required observable has no matching apparatus.
- The operator may need to set up fixtures (test data, accounts, isolated environments); Phase 1 checks preconditions before agents spawn.

## Execution Modes: Live vs Re-spawn-Per-Checkpoint

**Live is the default.** Spawn one Executor and one Validator, then continue each by agent ID with `SendMessage` (load it through ToolSearch if it is listed as deferred). If it is not available at all, fall back to **re-spawn-per-checkpoint**: a fresh Executor and Validator per checkpoint, each given the spec plus prior outcomes. In the fallback, only shared state such as browser tabs survives between spawns; auth tokens and in-process sessions held by an agent do not, and the Validator cannot ask a prior Executor for more.

In either mode, do not let an agent block on a long wait: it can exhaust its runtime budget before reporting. For waits over ~30 seconds, wait in the Orchestrator between turns or poll the apparatus at a short interval.

Note the mode in the run log under `## Orchestrator Notes`.

## Invocation

```
/mission-control:behavior-test <slug>
```

The argument is the spec's slug (no path, no extension). The skill resolves the spec via the project's `.flightops/ARTIFACTS.md` configuration (default: `tests/behavior/<slug>.md`).

## Run Lifecycle

### Phase 1: Load + Validate Spec

1. Read `.flightops/ARTIFACTS.md` to resolve the behavior-test directory.
2. Read the spec at `{resolved-dir}/<slug>.md`. If missing → STOP with instruction to author one inline (see AUTHORING.md) before running.
3. Validate spec shape — required sections: Intent, Preconditions, Observables Required, Steps table, Out of Scope. If any is missing or empty → STOP with a clear error.
4. Check every precondition you can observe yourself (URL responds, file exists, session is logged in) in one parallel batch. Ask the operator, in a single message, only about ones that fail or cannot be observed. If all hold, proceed without asking.
5. **Resolve cache mode.** Default is `cold`. If the spec has a top-level `**Cache:** warm` line, mode is `warm`. Pass the resolved mode to the Executor: Initial prompt. Record the mode in the run log's Orchestrator Notes.
6. Compute run timestamp `YYYY-MM-DD-HH-MM-SS` (UTC).
7. Compute the ephemeral evidence directory: `/tmp/behavior-tests/<project-slug>/<slug>/<ts>/`. Create it. **This is never under the project tree.** Evidence files (screenshots, snapshots, eval JSON, log captures) are local-only and not committed — they may contain PII (operator-visible chat, sidebar member lists, env-derived IDs) and are cheap to regenerate by re-running the spec. The only behavior-test artifacts that ever live in the project tree are the spec (`{behavior-test-dir}/<slug>.md`) and the run log (`{behavior-test-dir}/<slug>/runs/<ts>.md`).

**Crew models**: every spawn in this skill — Executor, Validator, any specialized validator, and each per-checkpoint re-spawn — uses the model the crew file assigns to that role, passed as the spawn's `model` parameter (`haiku`, `sonnet`, or `opus`). An omitted `model` runs the agent on this session's model, usually the most expensive one available; omit it only when the crew file assigns the role no model.

### Phase 2: Spawn Executor (live)

Spawn via `Agent` tool with `subagent_type: general-purpose`, using the **Executor: Initial** prompt from `.flightops/agent-crews/behavior-tests-execution.md` (fall back to the skill's shipped defaults if the project's crew file is missing). The initial prompt:

- Establishes the role: "you will perform each step's Actions when I send one. Do not advance until I send the next step."
- Hands over the full spec (so the Executor has context for what's coming).
- Establishes apparatus discovery — "scan registered MCPs by name pattern; report which observables you can measure."
- Establishes the per-step report format.
- **Establishes evidence-fidelity ordering**: for the browser frame, capture rendered state first (screenshot + accessibility snapshot) and treat DOM evals as supplementary diagnostic context, never as primary evidence. An element that's DOM-present but visually missing must be reported as such — `raw_state` describes what would be perceived, not just what was queried. See "Rendered State, Not Internal State" in AUTHORING.md.
- **Establishes cache mode.** Default `cold`: the Executor defeats apparatus cache (fresh browser tab + hard-reload, fresh HTTP connections, no inherited cwd) before its first Action. Mode `warm` (spec opt-in via `**Cache:** warm`) skips the defeat. Stale apparatus state masks real bugs — cold is the safe default; warm is only for specs that genuinely depend on prior-run state.

The bullets above are methodology protocol, not crew-file content. Crew files are project-modifiable scaffolding: before spawning, verify the project's crew prompt establishes each bullet, and append any that are missing or diverging directly to the spawn prompt. A project may customize phrasing and add project specifics; it cannot drop protocol.

Append the first checkpoint's Actions to the spawn prompt (Phase 4, step 1), and tell the Executor to do the apparatus scan and cold-mode cache defeat, then go straight on to them. No `[READY]` turn; this overrides a project crew prompt that asks for one. If the first checkpoint is a pure wait point, ask for the scan and cache defeat only. Keep the agent ID for `SendMessage`.

If the Executor signals `[BLOCKED:no-apparatus-<observable>]`, abort the run before Phase 3 (Validator is never spawned).

### Phase 3: Spawn Validator (live)

Spawn via `Agent` tool with `subagent_type: general-purpose`, using the **Validator: Initial** prompt. Same shape:

- Establishes the role: "you will judge each step's Expected Results when I send the Executor's raw state. Do not pre-judge upcoming steps."
- Hands over the full spec (Validator sees what's coming so it can flag spec-level concerns proactively).
- Establishes the per-step verdict format.
- **Establishes frame-aware judgment**: when an Expected Result is marked `[mixed-frame]`, weight the observable in the same taxonomy as the row's Action; the cross-frame observable is supplementary, present only to distinguish internal states the user-facing observable collapses. A pass on the user-facing observable plus a fail on the supplementary observable is a real fail (the system is behaving differently from the spec's distinguishing case); a fail on the user-facing observable is a fail regardless of the supplementary observable. See "Same Observable Taxonomy" in AUTHORING.md.
- **Establishes rendered-state precedence**: weight screenshot and a11y observations above DOM-state observations. An element that's DOM-queryable but not rendered (broken CSS, hidden ancestor, zero-sized chrome) is a fail at the user-perceivable level even when the DOM agrees with the Expected Result. The Validator's verdict reflects what a user sees, not what JavaScript can read. See "Rendered State, Not Internal State" in AUTHORING.md.
- **Establishes the evidence-for-pass rule**: a PASS verdict must cite at least one evidence file — the Executor's prose alone cannot support a pass. For browser-frame Expected Results the cited evidence must be rendered-state (screenshot or a11y snapshot). If the Executor's report lacks qualifying evidence, the Validator takes its own fresh observation; if it can't, the verdict is INCONCLUSIVE.

As in Phase 2, append any bullet the project's crew prompt is missing or contradicts.

Spawn it when the first Executor report arrives, with that checkpoint's Expected Results and report in the spawn prompt (Phase 4, step 3). No `[READY]` turn; this overrides a project crew prompt that asks for one. It reports spec-level concerns in `validator_notes` with its first verdict. Keep the agent ID.

### Phase 4: Checkpoint Loop

A **checkpoint** is a step that has an Expected Result — the point where the Validator judges. Steps without an Expected Result (actions-only setup rows) are not checkpoints; their Actions are folded into the next checkpoint's Executor turn. The cursor advances by checkpoint, not by row, so validation only fires where there's something testable. `N` is the step number of the checkpoint's row.

"SendMessage to X" below continues the persistent agent. In the re-spawn fallback it means a fresh agent given the spec + prior steps' outcomes, once per checkpoint, not per row.

For each checkpoint N (in step order):

1. **SendMessage to Executor**: the Actions of every step from after the previous checkpoint through step N, in order. "Perform them; report raw state when done." (If step N has no Actions — a pure wait point — skip the Executor call and go to step 4.)
2. Receive Executor's response: structured `{actions_taken, raw_state, evidence_paths, executor_notes}`. Save evidence files into the run's evidence dir.
3. **SendMessage to Validator**: "Checkpoint N's raw state from Executor: <executor's structured subset>. Expected Result(s): <row.expected_results>. Render verdict." (Pure wait point: send Expected Results only; allow polling/timeout.) Judge before advancing, so the Validator can still re-observe live state if the Executor's evidence is insufficient.
4. Receive Validator's response: structured `{verdict, reasoning, evidence_paths, validator_notes}`.
5. **Record checkpoint result** in the in-memory run log, noting any setup steps folded in.
6. **Continue without asking**, whatever the verdict, and report failures together in Phase 6. Two exceptions, both your call and noted in the run log:
   - Rerun the checkpoint once if the cause looks like the test itself (evidence lost, action misfired) and repeating its Actions is safe. Log both attempts.
   - Halt if the remaining checkpoints depend on the failed one. Mark them SKIPPED.

### Phase 5: Teardown

After the last step (or halt):

1. Write the run log file at `{behavior-test-dir}/<slug>/runs/<ts>.md`. Take environment and spec-quality observations from the `executor_notes` and `validator_notes` already returned.
2. Surface a concise summary to the operator.

### Phase 6: Operator Summary

```
behavior-test run: <slug> @ <timestamp>
  PASS: <n> / <total> checkpoints
  FAIL: <n> / <total> checkpoints
    - Checkpoint 3: <one-line reason>
  INCONCLUSIVE: <n> / <total> checkpoints
    - Checkpoint 5: <one-line reason>
  Evidence: <evidence-dir>
  Run log:  <run-log-path>
```

If any checkpoint failed or was inconclusive, ask the operator: re-run, fix system + re-run, update spec (which loops back to inline authoring during the active conversation), or mark known issue.

---

## Spec Format

The canonical spec format lives in `.flightops/ARTIFACTS.md` under the "Behavior Test — Spec" section — ARTIFACTS.md is authoritative; this skill validates each spec's shape against it at run time (Phase 1, step 4). For authoring guidance (interview shape, row conventions, common pitfalls), see [`AUTHORING.md`](./AUTHORING.md).

---

## Run Log Format

The format is the "Behavior Test — Run Log" section of `.flightops/ARTIFACTS.md`. Run status is `pass`, `fail`, `partial`, or `aborted`; checkpoint results are PASS, FAIL, INCONCLUSIVE, or SKIPPED. Add a header line giving the evidence path and saying it is local-only and not committed. Do not log routine decisions; note only the mode, cache mode, model overrides, re-runs, halts, re-spawns, and operator interventions.

---



## Evidence Handling

- Evidence lives only at the ephemeral path from Phase 1, never in the project tree. The run log is committed and is the artifact of record.
- File names follow `step-N-{type}.{ext}`; multiple captures of the same type within a step take an ordinal suffix in capture order (`step-N-screenshot-2.png`).
- The run log references evidence by file name only, without paths.

---

## Handoff Signals

Crew agents use these signals (Orchestrator parses from agent output):

| Signal | Emitted by | Meaning |
|--------|-----------|---------|
| `[STEP:N:done]` | Executor | All actions through checkpoint N (step number N) completed; structured report attached. |
| `[STEP:N:exception]` | Executor | An action en route to checkpoint N raised an exception; report includes the exception. |
| `[VERDICT:N:pass/fail/inconclusive]` | Validator | Checkpoint N verdict rendered; structured verdict attached. |
| `[BLOCKED:no-apparatus-<observable>]` | Executor | Required observable has no matching apparatus; abort the run. |
| `[BLOCKED:reason]` | Executor or Validator | Other blocking reason; abort the run. |

---

## Error Handling

- **Executor exception mid-checkpoint**: the Validator still judges the checkpoint from what was reported.
- **Agent lost or timed out**: re-spawn it with the full spec, prior outcomes, and the checkpoint to resume at. If a verdict still cannot be had, record INCONCLUSIVE.
- **`[BLOCKED]` or operator interrupt**: mark the run `aborted` and write the partial run log.

---

## Re-runs and Variants

Each re-run gets fresh Executor + Validator agents. Old run logs are kept; the operator prunes manually if desired. The spec is the source of truth across runs — if the system changed but the spec didn't, the run log reflects that.

A spec may declare Variants (parameterized re-runs). The skill runs each variant as a sub-run within the same timestamp directory: `runs/<ts>/variant-A.md`, etc. Overall verdict is PASS only if all variants pass.
