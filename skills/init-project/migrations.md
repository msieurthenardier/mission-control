# Init-Project Migrations

When `/mission-control:init-project` runs, it upgrades projects from earlier versions of Flight Control. Detection is not done here — `check-drift.sh` is the single source of migration detection; it emits a `migration-pending:{id}` line for each migration that applies. This file describes, per id, *why* the migration exists, the *actions* to apply, and the *user message* to show. Migrations are idempotent: once applied, the corresponding `migration-pending:{id}` no longer fires.

## Migration Registry

### 001 — Rename `.flight-ops/` to `.flightops/`

Early versions of Flight Control used `.flight-ops/` (with a hyphen). The current convention is `.flightops/` (no hyphen).

**Detected by** `check-drift.sh` → `migration-pending:001`.

**Actions:**

1. Rename the directory:
   ```bash
   mv ".flight-ops" ".flightops"
   ```
2. Update `.gitignore` if it references the old name:
   ```bash
   sed -i 's/\.flight-ops/\.flightops/g' ".gitignore"
   ```

**User message:**
> Renaming `.flight-ops/` → `.flightops/` (updated naming convention)

---

### 002 — Rename `phases/` to `agent-crews/`

Early versions stored crew definitions in `.flightops/phases/`. The current convention is `.flightops/agent-crews/`.

**Detected by** `check-drift.sh` → `migration-pending:002`. Apply after 001 (operates on the post-rename `.flightops/` path).

**Actions:**

1. Rename the subdirectory:
   ```bash
   mv ".flightops/phases" ".flightops/agent-crews"
   ```

**User message:**
> Renaming `phases/` → `agent-crews/` (updated naming convention)

---

### 003 — Update lifecycle states to unified model

Flight Control now uses a unified lifecycle for both flights and legs: `planning → ready → in-flight → landed → completed` (or `aborted`). This replaces the old divergent states:

- **Flights**: `diverted` → `aborted`; added `completed` after `landed`
- **Legs**: `queued` → `planning`; `review` → `landed`; `blocked` → `aborted`; added `ready` and `completed`

**Detected by** `check-drift.sh` → `migration-pending:003`. Apply after 001–002.

**Actions:**

1. Update state definitions in ARTIFACTS.md:
   - Replace flight status line: `planning | ready | in-flight | landed | diverted` → `planning | ready | in-flight | landed | completed | aborted`
   - Replace leg status line: `queued | in-flight | review | completed | blocked` → `planning | ready | in-flight | landed | completed | aborted`
   - If a legacy `State Tracking` table is present, replace flight state tracking: `planning → ready → in-flight → landed (or diverted)` → `planning → ready → in-flight → landed → completed (or aborted)`
   - If a legacy `State Tracking` table is present, replace leg state tracking: `queued → in-flight → review → completed (or blocked)` → `planning → ready → in-flight → landed → completed (or aborted)`
   - Replace `landed | diverted` → `landed | aborted` in debrief templates
   - Replace `landed/diverted` → `landed/aborted` in debrief templates
   - Replace `completed | in-flight | blocked` → `completed | landed | in-flight | aborted` in flight log templates

2. Update existing artifact files in the project (if any):
   - In flight artifacts: replace `**Status**: diverted` → `**Status**: aborted`
   - In leg artifacts: replace `**Status**: queued` → `**Status**: planning`, `**Status**: review` → `**Status**: landed`, `**Status**: blocked` → `**Status**: aborted`
   - In flight log entries: replace `**Status**: blocked` → `**Status**: aborted`

   Find artifacts using the locations defined in ARTIFACTS.md (typically the `missions/` directory for file-based projects).

**User message:**
> Updating lifecycle states to unified model: flights and legs now share `planning → ready → in-flight → landed → completed (or aborted)`

---

### 004 — Install behavior-test artifacts and crew

Behavior tests are a new acceptance-test paradigm (AI-driven, multi-step, Witnessed pattern) shipped via the `/mission-control:behavior-test` skill. Each project needs the spec/run-log format added to its `ARTIFACTS.md` and the Executor + Validator crew prompts installed at `.flightops/agent-crews/behavior-tests-execution.md` so the run skill can drive its agents through the project.

**Detected by** `check-drift.sh` → `migration-pending:004`. Apply after 001–003.

**Actions:**

1. Install the crew file (Executor + Validator role definitions + prompts):
   ```bash
   cp "${SKILL_DIR}/defaults/agent-crews/behavior-tests-execution.md" \
      ".flightops/agent-crews/behavior-tests-execution.md"
   ```
   If the destination already exists (operator may have a customized copy from a prior partial install), prompt: overwrite, skip, or diff-and-merge.

2. Append the behavior-test artifact sections to the project's `ARTIFACTS.md`:
   - Add the "Behavior Test — Spec" section + format example.
   - Add the "Behavior Test — Run Log" section + format example.
   - Add `tests/behavior/{slug}.md` line to the Directory Structure tree.
   - If the project's ARTIFACTS.md still uses a legacy `State Tracking` table (pre-encoding-only layout), add two rows for the behavior-test spec/run states. Newer layouts carry those states inline in the format blocks, so no table edit is needed.
   - Reference: the canonical sections live in `${SKILL_DIR}/templates/ARTIFACTS-files.md`.

   If the operator has heavily modified ARTIFACTS.md (e.g., uses a non-filesystem artifact backend), surface the proposed insertions and ask before writing. Defer to operator on placement.

**User message:**
> Installing behavior-test artifact sections (spec + run-log format) in ARTIFACTS.md and the run-time crew (Executor + Validator) at `.flightops/agent-crews/behavior-tests-execution.md`. These let `/mission-control:behavior-test {slug}` run behavior tests against this project. Existing artifacts unaffected.

---

### 005 — Install Git Conventions section

Branch and commit naming used to be hardcoded in the `/mission-control:agentic-workflow` skill. It now defers to a `Git Conventions` section in the project's `ARTIFACTS.md` (branch/commit naming is a project convention, not protocol). Projects initialized before this change lack the section, leaving the Flight Director with no branch-naming source.

**Detected by** `check-drift.sh` → `migration-pending:005`. Apply after 001–004.

**Actions:**

1. Append a `Git Conventions` section to the project's `ARTIFACTS.md`, using the Flight Control defaults as the starting point:

   ```markdown
   ## Git Conventions

   How flight work is named in version control. Skills read these — adjust them to match your VCS conventions.

   - **Flight branch**: `flight/{number}-{slug}` — created at flight start (`git checkout -b flight/{number}-{slug}`)
   - **Commit subject**: `flight/{number}: {description}`, with a `Mission: {mission-number}` trailer
   ```

   - Reference: the canonical section lives in `${SKILL_DIR}/templates/ARTIFACTS-files.md`.
   - If the operator has heavily modified ARTIFACTS.md, surface the proposed insertion and ask before writing. Defer to operator on placement.

**User message:**
> Adding a `Git Conventions` section (branch + commit naming) to ARTIFACTS.md. `/mission-control:agentic-workflow` now reads branch/commit naming from here instead of hardcoding it, so you can match your VCS conventions. Existing artifacts unaffected.

---

### 006 — Install Squawk artifact and conventions

Flight Control's smallest planning unit used to be a mission, so small defects and routine servicing items either ran off-methodology or got inflated into a maintenance mission. The **squawk** — a standalone artifact beside the mission → flight → leg hierarchy, driven by the `/mission-control:squawk` skill — fills that gap. Projects initialized before this change have nowhere to store one.

No crew file is needed: squawks reuse the existing `leg-execution.md` crew (Developer + Reviewer).

**Detected by** `check-drift.sh` → `migration-pending:006`. Apply after 001–005.

**Actions:**

1. Append a `Squawk` artifact section to the project's `ARTIFACTS.md`, alongside the other core artifacts (mission, flight, leg). It defines the location `squawks/{id}-{slug}.md`, the status set `open | in-progress | completed | deferred | escalated`, and the report/evidence/corrective-action/verification/sign-off/disposition format.

2. Add a squawk id convention to the naming conventions section:

   ```markdown
   - **Squawk ids**: Monotonically increasing integers, project-wide, zero-padded to a minimum of four digits and widening past that as needed (`0001`, `0002`, … `9999`, `10000`, …). Unbounded by design — a long-lived project will pass any fixed width. Never reused, even after a squawk is completed or escalated.
   ```

3. Add squawk branch and commit naming to the existing `Git Conventions` section (added by migration 005):

   ```markdown
   - **Squawk branch**: `squawk/{id}-{slug}` for a single squawk; `squawk/turnaround-{YYYY-MM-DD}` when completing a batch of two or more
   - **Squawk commit subject**: `squawk/{id}: {description}` for a single squawk; `squawk: turnaround {YYYY-MM-DD}` for a batch, with a `Squawks: {id}, {id}` trailer listing every id completed
   ```

4. Add `squawks/{id}-{squawk-slug}.md` to the Directory Structure tree.

   - Reference: the canonical sections live in `${SKILL_DIR}/templates/ARTIFACTS-files.md`.
   - If the operator has heavily modified ARTIFACTS.md (e.g. a non-filesystem artifact backend), surface the proposed insertions and ask before writing. Defer to the operator on placement and on how squawk ids map onto their backend.

**User message:**
> Adding a `Squawk` artifact section to ARTIFACTS.md, plus squawk id and branch/commit conventions. Squawks are standalone small fixes — one defect or one routine update, no mission required — logged and completed via `/mission-control:squawk`. They reuse your existing `leg-execution` crew, so no new crew file. Existing artifacts unaffected.

---

### 007 — Refresh CLAUDE.md for the mission-control plugin

Flight Control used to run from a separate mission-control checkout that held a registry of projects; the project's `CLAUDE.md` only pointed at `.flightops/`. It now ships as the `mission-control` Claude Code plugin and runs from the project itself, with skills invoked as `/mission-control:<skill>`. The Flight Director instructions that lived in mission-control's own `CLAUDE.md` (invoke `agentic-workflow` when a leg is ready, planning skills never touch source, spawned agents have no Skill tool, drift notices are recommend-only) now belong in the project's `CLAUDE.md`. Projects initialized before this change have a Flight Operations section without them.

**Detected by** `check-drift.sh` → `migration-pending:007`. Apply after 001–006.

**Actions:**

1. In the project's `CLAUDE.md` — whichever of `CLAUDE.md` or `.claude/CLAUDE.md` carries the Flight Operations section — replace the contents of that section with the current snippet from init-project's Step 7. Preserve anything the project added to that section that is not in the old default (extra reading order entries, project-specific notes) by carrying it below the snippet.

2. Crew files under `.flightops/agent-crews/` from before this change describe `{project-slug}` as coming from `projects.md` and give spawned agents a `{target-project}/` context. Both are informational — the slug is now the repository directory name (or the name from the git remote), and agents inherit the project root as their working directory. Offer to refresh them via init-project Step 6's review-against-defaults path; do not rewrite customized crew files silently.

**User message:**
> Refreshing the Flight Operations section of CLAUDE.md for the mission-control plugin: skills are now `/mission-control:<skill>` and run from this project, and the Flight Director instructions move here. Optionally refresh crew files to the latest defaults. Existing artifacts unaffected.

---

### 008 — Move the leg-execution crew to the flight-end review and commit

`/mission-control:agentic-workflow` used to review and commit after every leg: the Developer signalled `[HANDOFF:review-needed]`, a Reviewer checked that leg, and a commit agent signalled `[COMPLETE:leg]`. It now batches: legs land uncommitted, the Developer signals `[LAND:leg]`, and one review and one commit happen after the last autonomous leg. The skill loads its Developer and Reviewer prompts from the project's `.flightops/agent-crews/leg-execution.md`, so a project initialized before this change spawns agents that follow the old protocol while the Flight Director expects the new one — the Developer commits a leg it was told to leave uncommitted, and never emits the signal the Flight Director waits for.

Signals and the review/commit cadence are methodology, not project customization (the crew file's own note says so), which is why this crew-content change is a migration rather than the usual informational drift.

**Detected by** `check-drift.sh` → `migration-pending:008`. Apply after 001–007. Apply between flights: a flight already in progress under the old cadence should land first.

**Actions:**

1. Show the diff between the project's `leg-execution.md` and the current default at `${SKILL_DIR}/defaults/agent-crews/leg-execution.md` (init-project Step 6's review path). If the project's file is the old default unchanged, or the operator prefers it, overwrite with the current default and stop here.

2. Otherwise apply these edits to the project's file, preserving any project customization around them:
   - **Signals note**: `[COMPLETE:leg]` → `[LAND:leg]`.
   - **Interaction Protocol — Implementation**: the Developer marks the leg `landed`, updates the flight log, and signals `[LAND:leg]`; the Flight Director proceeds to the next leg. Drop any "signals `[HANDOFF:review-needed]`" step.
   - **Interaction Protocol — Code Review and Commit**: neither is a per-leg step. The Flight Director decides when to review and commit, makes the commits itself, and has every change reviewed before the PR is ready.
   - **Template Variables**: `{leg-number}` is available in `review-leg-design` and `implement` only.
   - **Implement prompt**: end with "update leg status to landed and report what you implemented and how you verified it. Do not commit. Signal [LAND:leg]." — replacing any "Do NOT commit yet — signal [HANDOFF:review-needed]" ending.
   - **Review, Review Accessibility, Fix Review Issues prompts**: `phase: flight-review`; remove the `leg: {leg-number}` line; review "all changes on the flight branch relative to its base" rather than "since the last commit".
   - **Commit prompt**: delete it, and drop commit from the Developer's actions. The Flight Director makes the commit.

**User message:**
> Updating `.flightops/agent-crews/leg-execution.md` to drop the per-leg review and commit: Developers now signal `[LAND:leg]` without committing, and the Flight Director decides when to review and commit. Your customizations are kept; only the protocol steps and prompts change. Existing artifacts unaffected.

---

### 009 — Install the Service Report artifact section

`/mission-control:service-report` sweeps a project's accumulated flight and mission debriefs for recurring methodology trends and sends them upstream to the mission-control repository as GitHub issues. It is operator-invoked on no cadence, typically after several missions. It needs somewhere to record what was sent and the evidence behind it — which the next sweep reads to avoid re-reporting — and a project-level switch for operators who cannot post to public repositories at all. Projects initialized before this change have neither, so the skill has no audit trail to write and no way to know the project has opted out.

**Detected by** `check-drift.sh` → `migration-pending:009`. Apply after 001–008.

**Actions:**

1. Append a `Service Report` artifact section to the project's `ARTIFACTS.md`, alongside the `Squawk` section. The canonical section lives in `${SKILL_DIR}/templates/ARTIFACTS-files.md` — location, the `**Upstream reporting**: enabled` switch, and the format block.

2. Add `service-reports/{id}-{report-slug}.md` to the Directory Structure tree, and a service report id line to Naming Conventions (same scheme as squawk ids, separate sequence).

3. Ask the operator whether upstream reporting should be `enabled` or `disabled` for this project, and write their answer into the new section. The template ships `unset` and the skill fails closed on it, so an unanswered switch opts the project out. Do not assume — ask. Per-report approval of the exact text applies regardless; this switch decides whether the channel exists at all.

4. Update the **Mission Debrief** artifact's methodology-feedback guidance in `ARTIFACTS.md`. Projects initialized before this change ask only for `{Improvements to Flight Control process itself}`; the current template asks for what each finding cost, how many flights it recurred in, and where it went (local fix, local lesson, or methodology observation). `/mission-control:mission-debrief` Phase 7 depends on that shape, and a later service report sweep can only find trends in observations that were recorded this way.

   Write this idempotently — check whether the guidance already asks for cost and recurrence before replacing it. Detection for this migration keys on the `Service Report` heading only, so this action gets no second chance to fire.

5. Add a **methodology observations** block to the Flight Debrief artifact format in `ARTIFACTS.md`, and a plugin version field to both the Flight Debrief and Mission Debrief formats. Flight debriefs are the sweep's primary corpus, and without a place to record them, `/mission-control:flight-debrief` Phase 4's output has no destination. The version is what lets a later sweep tell whether a difficulty survived a plugin release; it cannot be reconstructed after the fact.

   Per the skill–project boundary, suggest the heading rather than prescribing it — the project owns this file. Also idempotent, and covered by the same one-shot detection caveat as action 4.

   Existing debriefs stay as they are. A sweep reading a corpus written before this migration reports `unrecorded before {version}` rather than inventing a version span.

If the operator has heavily modified `ARTIFACTS.md` (e.g. a non-filesystem artifact backend), surface the proposed insertion and ask before writing. Defer to the operator on placement.

No crew file ships with this migration. The Redaction Reviewer is spawned with instructions issued directly from the skill, deliberately — it is a disclosure control, and a project-modifiable file is the wrong place to keep one.

**User message:**
> Adding a `Service Report` artifact section to ARTIFACTS.md, a project-level upstream reporting switch, a methodology observations block in the Flight Debrief format, and a plugin version field on both debrief formats. Service reports send recurring Flight Control **methodology** trends upstream as GitHub issues, found by sweeping your accumulated debriefs whenever you choose to run `/mission-control:service-report` — never anything about this project, and never without you approving the exact text first. Set the switch to `disabled` if this project must not post to public repositories. Existing artifacts unaffected.

---

### 010 — Name the interactive session as the Flight Director

The Flight Operations snippet installed by 007 told the Flight Director what to do when a leg is ready, but never said which session *is* the Flight Director. A session could read it as a role it switches into for execution, rather than the role it holds throughout. The current snippet states it outright: the session the human talks to is the Flight Director, and spawned agents are crew.

**Detected by** `check-drift.sh` → `migration-pending:010`. Apply after 001–009. Never pending alongside 007, which installs the current snippet itself.

**Actions:**

1. In the project's `CLAUDE.md` Flight Operations section (at the root or in `.claude/`, wherever check-drift found it), replace the **Flight Director role** paragraph with the one in init-project's Step 7 snippet. Leave the rest of the section, including anything the project added, as it is. If the project has rewritten that paragraph, show the new opening sentences and ask where they belong.

**User message:**
> Updating the Flight Director paragraph in CLAUDE.md's Flight Operations section: it now states that this session is the Flight Director and spawned agents are crew. Nothing else in the section changes. Existing artifacts unaffected.

---

### 011 — Install the Sortie artifact and conventions

Work between a squawk and a mission had no proportional vehicle. A small feature — one outcome, one cluster of design decisions, one flight — fails the squawk gate (it adds behavior, touches an interface, or needs a design call), yet a mission's full interview, separate artifact, and mission debrief cost more than the work. The **sortie** — a flight with no parent mission, carrying a short charter in the mission's place, planned via `/mission-control:sortie` — fills that gap. Projects initialized before this change have nowhere to store one.

No crew file is needed: sorties reuse the existing `flight-design.md`, `leg-execution.md`, and `flight-debrief.md` crews.

**Detected by** `check-drift.sh` → `migration-pending:011`. Apply after 001–010.

**Actions:**

1. Append a `Sortie` artifact section to the project's `ARTIFACTS.md`, alongside the other core artifacts, before the `Squawk` section. The canonical section lives in `${SKILL_DIR}/templates/ARTIFACTS-files.md` — location `sorties/{NN}-{slug}/flight.md`, and a format that is the flight format with the mission link and contributing criteria replaced by a charter (outcome, why now, success criteria, constraints).

2. Add a sortie number convention to the naming conventions section:

   ```markdown
   - **Sortie numbers**: Two-digit prefixes like missions (`01`, `02`, …), on their own project-wide sequence, widening past `99` as needed
   ```

3. Add sortie branch and commit naming to the `Git Conventions` section:

   ```markdown
   - **Sortie branch**: `sortie/{number}-{slug}` — created at sortie execution start
   - **Sortie commit subject**: `sortie/{number}: {description}`
   ```

4. Add the `sorties/{NN}-{sortie-slug}/` subtree (same files as a flight directory) to the Directory Structure tree.

   - If the operator has heavily modified ARTIFACTS.md (e.g. a non-filesystem artifact backend), surface the proposed insertions and ask before writing. Defer to the operator on placement and on how sorties map onto their backend — for a ticket-based backend, a sortie is typically a flight-level ticket with no parent epic.

**User message:**
> Adding a `Sortie` artifact section to ARTIFACTS.md, plus sortie numbering and branch/commit conventions. A sortie is a standalone flight with no parent mission — for one small outcome that needs a design call but not a mission — planned via `/mission-control:sortie`. It reuses your existing flight crews, so no new crew file. Existing artifacts unaffected.

---

### 012 — Retire the per-leg completion checklist from the Leg format

Migration 008 moved leg execution to the flight-end review and commit but only rewrote the crew file. The old protocol has a second carrier: projects initialized before the skill/ARTIFACTS.md boundary split still have a per-leg completion checklist in the Leg format of `.flightops/ARTIFACTS.md` — mark the leg `completed`, check it off in `flight.md`, land the flight and check it off in `mission.md` on the final leg, commit, signal `[COMPLETE:leg]`. `/mission-control:flight` copies that format into every new leg, and the Developer reads the leg, so each leg hands the Developer instructions that contradict its prompt: commit one leg on its own, emit a signal the Flight Director is not waiting for, and set statuses the flight-end review exists to gate.

The current template has no checklist. The protocol lives in `FLIGHT_OPERATIONS.md`, which re-syncs, so it cannot drift again. Like 008, this is a migration rather than informational drift because signals and the commit cadence are methodology, not project customization.

**Detected by** `check-drift.sh` → `migration-pending:012`, when `ARTIFACTS.md` names the retired `[COMPLETE:leg]` signal. Apply after 001–011. Apply between flights: a flight already in progress under the old checklist should land first.

**Actions:**

1. In `.flightops/ARTIFACTS.md`, find the leg completion checklist in the Leg format — the one that names `[COMPLETE:leg]` — and delete it. Completion steps are Flight Control protocol, driven by the execution workflow.
   - Do not rewrite the checklist to match the new protocol: a copy in a file that never re-syncs is what drifted.
   - If the project added its own items to the checklist, show them to the operator and keep any that are project convention rather than protocol.

2. Find leg artifacts (per `ARTIFACTS.md`) whose status is `planning` or `ready` and that carry the old checklist — they will be executed under the new protocol. List them for the operator and, on confirmation, delete it from each. Leave legs at `in-flight` or later alone: they are records of flights run under the old protocol.

**User message:**
> Removing the leg completion checklist from `.flightops/ARTIFACTS.md`; the protocol is in `FLIGHT_OPERATIONS.md`. The old checklist told the Developer to commit each leg and signal `[COMPLETE:leg]`, which contradicts the flight-end review and commit. Legs not yet started get the same change with your confirmation; legs already flown are left as they are.

---

### 013 — Install the Maintenance Report artifact section

`/mission-control:routine-maintenance` defers entirely to `ARTIFACTS.md` for where maintenance reports live and what they contain: it reads prior reports to carry deferred findings forward, writes a new one, and links a scaffolded maintenance mission back into it. The `Maintenance Report` section was added to the template when that skill shipped, without a migration, so projects initialized before then have no such section. In those projects the skill has no location to read prior reports from and no format to write, and each run guesses both.

No crew file is needed: the `routine-maintenance.md` crew is installed by init-project's missing-crew path (`crew-missing:routine-maintenance.md`).

**Detected by** `check-drift.sh` → `migration-pending:013`. Apply after 001–012.

**Actions:**

1. Append a `Maintenance Report` artifact section to the project's `ARTIFACTS.md`, alongside the other supporting artifacts (after the Mission Debrief section in the default layout). The canonical section lives in `${SKILL_DIR}/templates/ARTIFACTS-files.md`: location `maintenance/{YYYY-MM-DD}.md`, and a format with the Flight Ready / Maintenance Required assessment, findings by category, a severity summary, known debt carried forward, recommendations, and the section reserved for a link to a scaffolded maintenance mission.

2. Add `maintenance/{YYYY-MM-DD}.md` to the Directory Structure tree.

3. If the project already has maintenance reports somewhere (for example a `maintenance/` directory written by an earlier run that guessed), point the new section's location at where they actually are, rather than moving them, and tell the operator what was found.

   - If the operator has heavily modified ARTIFACTS.md (e.g. a non-filesystem artifact backend), surface the proposed insertion and ask before writing. Defer to the operator on placement and on how a maintenance report maps onto their backend.

**User message:**
> Adding a `Maintenance Report` artifact section to ARTIFACTS.md. `/mission-control:routine-maintenance` reads earlier reports and writes new ones at the location and in the format this section defines; without it, each run guesses both. Existing artifacts unaffected.

---

### 014 — Remove the skill namespace from artifact file names

When Flight Control became a plugin, skill names were namespaced as `/mission-control:<skill>` by a find/replace that also caught file paths. The `ARTIFACTS.md` template shipped to new projects then gave the mission, flight, flight debrief, and mission debrief locations as `mission-control:mission.md`, `mission-control:flight.md`, `mission-control:flight-debrief.md`, and `mission-control:mission-debrief.md`, and the Maintenance Report's mission link pointed at the same wrong name. Skills follow those locations, so a project initialized from that template may have artifacts under names with a colon. A colon is invalid in Windows file names, and other skills, tools, and links that expect `mission.md` will not find them.

**Detected by** `check-drift.sh` → `migration-pending:014`, when `ARTIFACTS.md` names a file `mission-control:<name>.md`. Apply after 001–013.

**Actions:**

1. In `.flightops/ARTIFACTS.md`, remove the `mission-control:` prefix from every file name, leaving `/mission-control:<skill>` skill references untouched (they never end in `.md`):
   ```bash
   sed -i -E 's#mission-control:([A-Za-z0-9_-]+\.md)#\1#g' ".flightops/ARTIFACTS.md"
   ```

2. Find artifacts already created under the wrong names, at the locations `ARTIFACTS.md` defines (typically under `missions/`):
   ```bash
   find . -path ./.git -prune -o -name 'mission-control:*.md' -print
   ```
   List them for the operator and, on confirmation, rename each to its name without the prefix, using `git mv` when the file is tracked. If a file with the target name already exists next to it, do not rename: show both to the operator and let them decide which to keep.

3. Update links inside artifacts that point at a renamed file (for example a flight's link to its mission, or a maintenance report's "triggered by" link), using the same substitution as action 1, limited to the artifact directories.

**User message:**
> Fixing artifact file names in ARTIFACTS.md: mission, flight, and debrief locations read `mission-control:mission.md` and similar, left over from the plugin's skill renaming. Any artifacts already created under those names are renamed with your confirmation, and links to them updated. Skill references like `/mission-control:flight` are unaffected.

---

### 015 — Refresh crew files for the 2.0 protocol

Version 2.0 reuses agents instead of spawning a fresh one for each task: one Developer carries over between legs and through review fixes, the Flight Director makes the commit, behavior-test agents stay alive for the whole run, and routine maintenance replaces the roundtable with a single Architect pass. The skills override older crew text, but an agent given an old prompt still reads conflicting instructions.

**Detected by** `check-drift.sh` → `migration-pending:015`, when a crew file still describes one of those older protocols. Apply after 001–014, and between flights.

**Actions:**

1. Compare every file in `.flightops/agent-crews/` with its default in `${SKILL_DIR}/defaults/agent-crews/`. In one message, list the files that differ and, for each, any project customization found (added roles, changed models, extra prompt instructions).
2. For a file with no customization, overwrite it with the default.
3. For a customized file, ask whether to take the default, take the default with the customizations carried over (recommended), or keep the file as it is. If it is kept, add `<!-- migration-015: kept -->` at the end of the file so this migration stops being reported.

**User message:**
> Refreshing `.flightops/agent-crews/` for version 2.0: agents are reused across legs and review rounds, and several prompts are shorter. Files you have customized are changed only with your agreement.

---

### 016 — Shorten the artifact formats

Version 2.0 trims the formats in `ARTIFACTS.md` that made agents write the same thing twice: the leg's inputs, outputs, and file list, the flight's pre-flight and completion checklists, the flight briefing, the flight log's session notes, and overlapping debrief sections. Projects that keep the old formats still work; their agents just write more.

**Detected by** `check-drift.sh` → `migration-pending:016`, when `ARTIFACTS.md` still has a Flight Briefing section, a Files Affected section in the leg format, or closing summaries in the behavior-test run log. Apply after 001–015. Existing artifacts are not rewritten.

**Actions:**

1. Compare the project's `ARTIFACTS.md` with `${SKILL_DIR}/templates/ARTIFACTS-files.md` for the mission, flight, leg, sortie, squawk, flight log, debrief, and behavior-test run-log formats, and the Flight Briefing section.
2. Show the operator which formats would change and any project-specific fields found in them, then ask once whether to update.
3. On yes, replace each old format with the template's, carrying over project-specific fields. Leave locations, naming, Git Conventions, the upstream reporting setting, and project-defined create- and transition-time actions as they are. Remove the Flight Briefing section only if the project does not use briefings.
4. If the operator keeps any of the old formats, add `<!-- migration-016: kept -->` at the end of `ARTIFACTS.md` so this migration stops being reported.

**User message:**
> Shortening the artifact formats in ARTIFACTS.md for version 2.0, so agents write less for each leg, flight, and debrief. Locations, conventions, and your own fields are kept, and existing artifacts are not touched. You can keep the current formats if you prefer.

---

### 017 — Stop agents reading every methodology file first

The Flight Operations section of `CLAUDE.md` told every reader to open all of `.flightops/` before any work. Spawned agents load `CLAUDE.md` too, so each one read the whole `ARTIFACTS.md` and a crew file whose prompt it had already been given. The current section says to read what the skill or prompt names.

**Detected by** `check-drift.sh` → `migration-pending:017`, when the Flight Operations section still has the "read these files in order" list. Apply after 001–016. Never pending alongside 007, which installs the current snippet itself.

**Actions:**

1. In the `CLAUDE.md` that carries the Flight Operations section (at the root or in `.claude/`; both if both have it), replace the reading list and its introduction with the **What to read** paragraph from init-project's Step 7 snippet. Leave the rest of the section as it is.
2. If the project added its own entries to the list, keep them below the paragraph, saying when each is worth reading.

**User message:**
> Replacing the reading list in CLAUDE.md's Flight Operations section: agents now read only what their skill or prompt names, instead of every methodology file. Anything you added to the list is kept.

---

## Adding Future Migrations

To add a new migration:

1. Assign the next sequential ID (e.g., `018`)
2. Add its detection to `check-drift.sh` — emit `migration-pending:{id}` when the migration is needed, and nothing once it's been applied (idempotent)
3. Document it here: rationale, the **Actions** to perform (prefer `mv` over copy-and-delete to preserve file contents and git history), and a short **User message**
4. Note ordering if it depends on an earlier migration having run
5. Keep migrations non-destructive: rename and update references, never delete user content
