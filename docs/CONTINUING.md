# Continuing the Agentic Starter Kit

Start here when resuming this project. Read the four governing specifications, in
precedence order:

1. [Progressive-Disclosure Policy Split](superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md)
   — approved 2026-07-15. This is a targeted amendment to design (2) below: where that
   design says the installed policy is a single self-contained always-loaded file, this
   design takes precedence and splits it into an under-30-line core (`AGENTS.md`,
   `Policy version: 0.3.0`) plus an on-demand `sdlc` personal skill installed at setup.
   Everything else in design (2) — the one-time adoption model, setup orchestration,
   backup/replace and refusal semantics, dependency behavior, project entry ritual
   semantics, and conformance approach — remains in force unchanged. "Self-contained"
   now describes the installed user-level *state* (core + skill together), not a single
   file.
2. [One-Time Global Agent Setup](superpowers/specs/2026-07-15-one-time-global-setup-design.md)
   — approved 2026-07-15. This is the governing model for adoption and orchestration: a
   fresh agent is pointed at this repository once, follows `SETUP.md`, and installs a
   self-contained user-level policy plus the Flux and Superpowers workflow dependencies.
   It supersedes the per-target-repository bootstrap workflow, per-project policy
   copying, and template mapping described in the two specs below, and its
   policy-packaging decision is amended by design (1) above.
3. [First-Use Workflow Dependency Installation](superpowers/specs/2026-07-15-first-use-dependency-installation-design.md)
   — approved 2026-07-15. Its dependency behavior (absent-only installation,
   valid-existing no-op without upstream lookup, protected-state preservation,
   latest-official resolution, receipts, and rollback) remains in force unchanged under
   the one-time global setup design; only its surrounding per-repository orchestration
   was replaced.
4. [Agentic Development Starter Kit](superpowers/specs/2026-07-14-agentic-starter-kit-design.md)
   — approved 2026-07-14, the original design. Retained as historical context; its
   bootstrap-a-target workflow, per-project policy copying, and template mapping are
   superseded by design (2) above and must not be followed.

## Current state

The rework from "bootstrap each target repository" to "one-time global agent setup" is
implemented and merged on `main`. The prior effort's baseline is `7a0ebae`; the rework's
approved spec is `c490060` and its implementation plan is `03f9fda`. Six of the plan's
tasks are complete:

- **Task 1** (`e10ea90`, fix `7713feb`) — made `AGENTS.md` the self-contained,
  installable, user-level policy at policy version `0.2.0`, with nine top-level sections
  and a project entry ritual whose continuing-project branch handled partial kit state
  (restore what is present, report gaps, offer to fill them) — since superseded by the
  `0.3.0` core-plus-skill split recorded below.
- **Task 2** (`aca766c`, fix `774afed`) — `SETUP.md` replaces the deleted `BOOTSTRAP.md`
  as the one-time setup orchestration: one combined confirmation covering every
  user-level change, per-part decline, byte-identical backups under
  `$HOME/.agentic-starter-kit/backups/`, and created-file rollback on failure.
- **Task 3** (`50715c2`) — `docs/DEPENDENCIES.md` is reframed from bootstrap-step context
  to setup context; the dependency behavior contract itself is unchanged.
- **Task 4** (`47a43f7`) — `README.md` is rewritten for one-time adoption; its status
  block currently reads `## Current repository status: NOT READY`, pending the dry run
  and conformance evidence below.
- **Task 5** (`e903ff9`) — `templates/` is deleted; the required project-document
  structure now lives inline in `AGENTS.md`; guides and the documentation index were
  swept for the one-time model.
- **Task 6** (`0684d81`) — `tests/CONFORMANCE.md` is reworked to 12 S-series (one-time
  setup) and 10 B-series (post-setup behavior) scenarios, each defined for Claude Code
  and Codex.
- **Task 8** — the repository-wide consistency sweep was run and reported pass at the time
  (links resolved, no stale bootstrap-model references outside marked history, no
  runtime requirements, no secrets or personal paths). A later whole-branch final
  review found one broken link in the implementation plan; it has now been fixed.
- **Task 9** — the fresh-user acceptance dry run met its observable outcomes on Claude
  Code on 2026-07-15 in an isolated profile: one-time setup through `Setup complete`
  (existing-file backup byte-identical and replaced; Flux `2b90b56` installed to both
  harness skill paths; Superpowers v6.1.1 installed and enabled via the discovered
  `superpowers@superpowers-dev` identifier), refusal with verified zero writes,
  repeat-run no-op, and the three entry-ritual walkthroughs (new, existing, continuing —
  including the docs-only and flux-only partial-state subcases) under the installed
  policy alone. This was a dry run, not a formal scenario run: setup was exercised
  through Claude Code tooling and the behavior walkthroughs through simulated
  fresh-agent sessions, with variances (live official upstreams, orchestrator-as-user,
  simulated sessions, and per-scenario fixture mismatches) recorded. Evidence records
  live in `tests/evidence/claude-code/acceptance-dry-run/` and are linked from the
  Notes of six Claude Code ledger cells (S-02, S-03, S-04, B-01, B-02, B-03); all 44
  cells, those six included, remain `NOT RUN` pending formal fixture-based runs.

No commit in this rework has been pushed, and no personal or evaluator user-level profile
has been mutated (verified by before/after fingerprints during the dry run). The
repository remains `NOT READY` until the formal fixture-based conformance runs and live
Codex validation are complete; the recorded dry-run variances are: live official
upstreams instead of controlled fixtures, the evaluator's orchestrator playing the user,
simulation-frame subagents for the B-series (the policy content is identical, but a real
fresh harness session was not used), and Codex exercised only at the file-operation
level.

### Progressive-disclosure policy split (later effort, 2026-07-15)

After the above rework merged, the user asked to cut the always-loaded policy under 30
lines with no behavior regression. This is a separate, later effort with its own spec
and plan and its own Task numbering (distinct from Tasks 1-9 above): approved spec
`9b6d5fe` (design (1) above), implementation plan `e1d5ba2`. All seven of its tasks are
merged on `main`:

- **Task 1** (`d6bd17d`, fix `8c281ac`) — `AGENTS.md` is now the 29-line core at
  `Policy version: 0.3.0`; the full procedural detail moved to a new
  `skills/sdlc/SKILL.md` personal skill; the privacy gate and named Git operations were
  restored in the follow-up fix.
- **Task 2** (`bb11cb8`) — `SETUP.md` installs and verifies the core-plus-skill pair;
  skill backup and rollback are symmetric with the core's; `docs/DEPENDENCIES.md` marks
  the `sdlc` skill as kit content, not a third-party dependency.
- **Task 3** (`841b440`) — `README.md`, the documentation index, `docs/GLOSSARY.md`, and
  `DEPLOYMENT-READINESS.md` were swept to describe the core-plus-skill pair.
- **Task 4** (`229be19`) — `tests/CONFORMANCE.md` scenario definitions now verify the
  pair (core version/elements plus skill presence and matching version marker); the
  ledger and prior dry-run evidence records were left untouched.
- **Task 5** — this file, `docs/LESSONS.md`, the one-time-global-setup
  spec's amendment pointer, and this Flux session record the split and its
  cross-references.
- **Task 6** (`f99123d`) — the repository-wide consistency sweep's link gate ran clean;
  the version-string and stale-single-file gates each hit the same one occurrence, this
  file's prior-effort Task 1 bullet's historical `0.2.0`/nine-sections mention, accepted
  at the time as marked history. The whole-branch final review then flagged that
  accepted hit as an active contradiction, which the Task 1 bullet above has since been
  reworded to resolve, so both gates now run clean.
- **Task 7** — the regression dry run passed on 2026-07-15 in a fresh isolated profile:
  setup installed and verified the core-plus-skill pair (backup+replace exercised for
  BOTH a pre-seeded policy file and a pre-seeded different-content `sdlc` skill
  directory), refusal produced verified zero writes, the repeat run verified as a no-op
  reporting `Setup complete`, and the B-01/B-02/B-03 walkthroughs (including docs-only
  and flux-only subcases) reproduced every 0.2.0-run observable outcome from the
  29-line core with the `sdlc` skill demonstrably consulted. One instructive finding:
  under a simulation frame that omitted harness-style skill surfacing, the first B-02
  attempt did not discover the skill and honestly degraded (correct core behavior);
  the harness-faithful re-run passed in full. Evidence:
  `tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/`.

All 44 conformance ledger cells remain `NOT RUN` (the regression evidence is linked
from the six exercised rows' Notes without changing any result); no commit from this
effort has been pushed. The 0.3.0 split is implemented and regression-validated; the
repository remains `NOT READY` pending formal fixture-based conformance runs and live
Codex validation, as before.

The historical Flux session for the original design is
[agentic-ai-starter-kit](../.flux/sessions/2026-07-14-122225-agentic-ai-starter-kit.md).
The active session for this rework is
[implement-agentic-development-starter-kit-v1](../.flux/sessions/2026-07-14-implementation-v1.md).
Treat both as session history; use this file and the four specs above as the durable
sources of truth.

## Locked decisions

- The kit is adopted once per user, not once per project: a fresh agent is pointed at
  this repository a single time, before any project work, and never needs it again after
  a successful setup.
- The installed policy lives at user level only — `$CLAUDE_CONFIG_DIR/CLAUDE.md` (or
  `$HOME/.claude/CLAUDE.md`) for Claude Code, `$HOME/.codex/AGENTS.md` for Codex — plus
  the `sdlc` personal skill (`$CLAUDE_CONFIG_DIR/skills/sdlc` or
  `$HOME/.claude/skills/sdlc` for Claude Code, `$HOME/.agents/skills/sdlc` for Codex). No
  per-project policy copy or pointer is created.
- "Self-contained" now describes the installed user-level *state* as a pair, not a
  single file: the under-30-line `AGENTS.md` core (triggers, hard approval and secrets
  gates, honesty rules, and a pointer to the skill) plus the `sdlc` skill (the full
  entry-ritual procedures, the four required project-document structures, workflow and
  Superpowers mandates, Flux continuity, and subagent/model right-sizing). Required
  project-document structure is inlined in the `sdlc` skill, not the core. No post-setup
  behavior depends on reading this repository.
- The installed policy mandates Flux, which drives per-project continuity and doc
  scaffolding (`docs/project-overview.md`, `docs/DECISIONS.md`, `docs/CONTINUING.md`,
  and an on-demand `docs/RUNBOOK.md`) in every project the agent subsequently works in.
- An existing user-level instruction file is backed up byte-identically to
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>` and replaced only after
  one combined, plain-language confirmation; declining a part makes zero writes for that
  part, and declining everything makes no user-level writes at all. An existing `sdlc`
  skill directory is backed up the same way, to
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-sdlc/`, with the backup verified
  identical to the original file-by-file rather than by a single byte comparison.
- `templates/` is deleted; there is no per-project template-copy step.
- The audience is tech-aware non-developers who need an agent to teach and enforce basic
  SDLC practices; the kit is stack-neutral and supports any kind of software project.
- Git plus native agent file operations are the only core technical prerequisites; no
  required workflow invokes Python, Node, or another language runtime.
- Flux and any repository that aggregates it are read-only references; starter-kit
  policy and setup orchestration remain owned in this repository.
- Existing project instructions are never overwritten or automatically merged.
- The agent must get design approval before implementation and explicit approval before
  deployment, destructive actions, purchases, credential handling, or material security
  decisions.
- Completion and deployment-readiness claims require fresh evidence. Readiness is
  reported as `READY`, `READY WITH RISKS`, or `NOT READY`.
- This rework carries standing commit authorization (no push or publication), recorded
  2026-07-15 in the
  [implementation plan's](superpowers/plans/2026-07-15-one-time-global-setup.md) Global
  Constraints.
- V1 does not generate application code, choose a technology stack, install project
  runtime plugins, or deploy software.

## Exact next-session steps

1. Read this file, the [progressive-disclosure policy split design](superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md),
   the [one-time global setup design](superpowers/specs/2026-07-15-one-time-global-setup-design.md),
   the [documentation index](README.md), and [lessons](LESSONS.md).
2. Inspect `git status` and confirm `main` is clean and up to date with the commits
   listed in Current state above. Preserve any existing worktree changes.
3. Confirm the progressive-disclosure effort's Tasks 6-7 evidence is in place: Task 6's
   repository-wide consistency sweep result is recorded above, and Task 7's regression
   dry-run evidence is at
   [`tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/`](../tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/).
   Both verify the installed core-plus-`sdlc`-skill pair together, not `AGENTS.md` alone.
4. Execute the remaining conformance ledger: run the still-`NOT RUN` S-series and
   B-series scenarios in `tests/CONFORMANCE.md` for both Claude Code and Codex in
   isolated evaluator profiles (temporary `HOME`, `CLAUDE_CONFIG_DIR`, and harness
   configuration; never the evaluator's real user setup), using the controlled fixtures
   the scenarios specify. Formal runs must verify both the core and the `sdlc` skill
   (version markers and required elements for each). Record secret-free receipts,
   activation and rollback evidence, and actual outcomes, replacing `NOT RUN` with the
   observed result.
5. Re-run the six dry-run-evidenced scenarios (S-02, S-03, S-04, B-01, B-02, B-03) as
   formal fixture-based executions to clear the recorded variances (live upstreams,
   orchestrator-as-user, simulation-frame subagents).
6. Perform live Codex validation — the 2026-07-15 dry run exercised Codex only at the
   file-operation level — recording evidence in the Codex ledger rows each run
   exercises.
7. Assess readiness from the fresh evidence, then update the conformance ledger, the
   active Flux session, `README.md`'s status block, and this file with the result and
   any remaining risk.
8. Obtain explicit authorization before any push, publication, deployment, or release
   action; commit authorization for this effort is already standing (see Locked
   decisions).

## Verification and release criteria

Before calling this rework complete:

- All internal Markdown links resolve and the onboarding path is understandable without
  prior SDLC knowledge.
- The compact core (`AGENTS.md`, under 30 lines) and the `sdlc` skill together contain
  every required policy element from the governing design's "Installed policy content"
  section; the core contains no repository-relative runtime dependency,
  personal path, secret, or fixed product pin.
- `SETUP.md`, `README.md`, `docs/DEPENDENCIES.md`, and `tests/CONFORMANCE.md` describe
  the same one-time promise with no surviving per-repository bootstrap claim outside
  clearly marked superseded history.
- No required workflow invokes Python, Node, or another language runtime.
- No secrets, personal paths, stale project-specific rules, or unlicensed copied content
  are present in the distributed policy, adapters, or setup guidance.
- Flux and Superpowers resolve from their official latest-version policies, with
  license, immutable revision, retrieval, installation, receipt, and verification
  evidence.
- Every conformance ledger row contains separately captured Claude Code and Codex
  evidence; scenario definitions alone are not execution evidence.
- The fresh-user dry run described in the governing design's "Acceptance" section passes:
  setup completes (or resumes idempotently to completion), and the new-project,
  existing-project, and continuing-project ritual branches behave as specified under the
  installed policy alone.
- Installation receipts and activation evidence prove both workflow dependencies are
  available without exposing credentials or altering an evaluator's real user setup.
- The final worktree is reviewed, documentation reflects actual behavior, and any
  remaining risk is explicitly recorded.

## Remaining risks

These minors were raised by task reviews during the 2026-07-15 rework and are not yet
resolved. Track them here until a task closes each one:

- `SETUP.md` §3 does not specify halt-vs-continue behavior when verification fails at one
  destination but other destinations remain to process.
- The installed policy body has no dedicated secret-scan S- or B-series scenario (a
  residual gap from the original design's P-03).
- The exact byte range that counts as "`AGENTS.md` body" for hash and content
  comparisons during policy verification is undefined.
- `docs/README.md`'s guide descriptions must be kept in sync by hand as guide files
  evolve; there is no automated check for drift.
- The 2026-07-15 acceptance dry run's Superpowers install added the marketplace from the
  default branch instead of pinning at the resolved tag as `docs/DEPENDENCIES.md`
  requires; the checkout commit was verified equal to the v6.1.1 tag commit for that
  run. Formal runs must pin at the tag, and evaluators should verify the pin mechanism
  explicitly rather than relying on the checkout commit happening to match.

Do not deploy, tag, or publish a release merely because the documents exist. The
implementation and conformance evidence must be complete.
