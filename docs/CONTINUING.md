# Continuing the Agentic Starter Kit

Start here when resuming this project. Read the four governing specifications, in
precedence order:

1. [Progressive-Disclosure Policy Split](superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md)
   — approved 2026-07-15. This is a targeted amendment to design (2) below: where that
   design says the installed policy is a single self-contained always-loaded file, this
   design takes precedence and splits it into an always-loaded core (`AGENTS.md`) plus an
   on-demand `sdlc` personal skill installed at setup. Read that spec's core content
   contract together with its dated 2026-07-15 amendment: the policy pair has since moved
   on (currently `Policy version: 0.5.0`), and the amendment — not the original contract —
   states what the core carries and what it costs.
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

### Core absorbs personal coding-practice and security guidance (later effort, 2026-07-15)

Later the same day, the user asked the installed policy to absorb the coding-practice and
security guidance carried in their personal global instructions, so that guidance holds
even in a session where the `sdlc` skill fails to load. `AGENTS.md` moved to
`Policy version: 0.4.0`, gaining `## Code craft`, `## Security baseline`, and
`## Working with the user` sections; `skills/sdlc/SKILL.md` moved to the matching
`0.4.0` marker, gaining a `## Code craft in practice` section and a much deeper
`## Security essentials` section, with duplicated wording trimmed so the core states each
rule once. The rationale: the user judged the always-loaded core to be the robust driver
the agent relies on every turn, and accepted a larger core (roughly 1,000 tokens) to
carry coding-practice and security judgment that must be present even if the skill fails
to load — a risk the split effort's Task 7 B-02 attempt-1 finding above had already shown
was real, when a simulation frame that omitted harness-style skill surfacing left the
skill undiscovered.

This change was implemented directly, at the user's explicit direction, without the
spec-and-plan cycle the two efforts above followed. The core content contract in the
progressive-disclosure spec, which mandated an under-30-line core, is superseded by a
dated amendment on that spec rather than a rewrite of it; a follow-on note retires the
now-stale core/skill mapping in the one-time-setup spec's own amendment.

At the user's direction the regression dry run was then repeated against `0.4.0`
(evidence in
[`tests/evidence/claude-code/acceptance-dry-run/2026-07-15-core-0.4.0/`](../tests/evidence/claude-code/acceptance-dry-run/2026-07-15-core-0.4.0/)):
the setup passes (backup+replace of both the policy file and a different-content skill
directory, refusal with zero writes, repeat no-op) and all five behavior walkthroughs
(new; existing first contact; continuing full, docs-only, and flux-only) met their
outcomes from the larger core, with the `sdlc` skill consulted in every walkthrough and
zero fixture mutation. The expanded required-core-element verification was exercised at
both policy destinations. Two variances are specific to that run: dependencies were
copied from an existing local installation rather than installed from live official
upstreams (the `0.4.0` change does not amend the dependency contract, which the
policy-split run exercised against live upstreams the same day), and one walkthrough's
inspection command was declined by the sandbox mid-run, narrowing that subcase's restore
evidence. It was not a formal scenario run; every ledger cell remains `NOT RUN`. No
commit from this change has been pushed; the repository remains `NOT READY`.

Two findings from that run are worth carrying forward. The new core content proved live
rather than merely installed: the existing-project walkthrough independently found a real
XSS in its fixture and tied it to the requested export feature, and three walkthroughs
applied the security baseline's conditioning clause by declining to manufacture a surface
the project lacked. Separately, a pre-existing inconsistency surfaced — the core
classifies continuing projects partly on `.flux/` state and this repository uses `.flux/`,
but the installed Flux commands describe session state at `.claude/.sessions/`. It did not
affect classification in any subcase and predates `0.4.0`, so it is not a regression, but
the two paths should be reconciled; it is recorded in Exact next-session steps below.

### Documentation timing added to the skill (later effort, 2026-07-15)

The user asked whether the policy actually tells an agent to document code changes at the
right moments — particularly at feature completion and before commits. It did not. The
skill defined the four document structures well, but the workflow sequence contained no
documentation step at all; `docs/DECISIONS.md` had a structure and no trigger; and
`docs/CONTINUING.md`'s trigger was the undefined phrase "update at handoff points".
Nothing connected documentation to the commit gate.

The `0.4.0` change had made this worse. The skill's workflow section previously ended
with "update documentation when behavior, decisions, or user expectations change". The
0.4.0 review correctly flagged it as duplicating the core's new
keep-documentation-current rule, and it was deleted — but it was the only documentation
touchpoint in the workflow sequence, so the deletion took that count from one to zero.
The duplication call was right; the fix should have replaced the restatement with the
timing the core cannot express, not removed it. The `0.4.0` regression dry run did not
catch this because every walkthrough stops at an approval gate long before the workflow
reaches its documentation step.

At `Policy version: 0.5.0` the skill now: records a consequential decision in
`docs/DECISIONS.md` at design approval, while the alternatives are still fresh; carries
documentation steps in the workflow sequence — one for `docs/DECISIONS.md` and
`docs/project-overview.md` after review, and one for `docs/CONTINUING.md` at the
readiness report, which lands after verification so that verification state is never
recorded ahead of the evidence that supports it; conditions the `docs/CONTINUING.md`
trigger on whether a commit, a completed feature, or a session end would otherwise leave
a fresh session with a stale picture; and requires documentation to travel in the same
commit as the code it describes. The user chose **proportionate** rather than blocking: a
one-line fix may need no documentation update, and the agent judges by what a fresh
session would be misled by, not by diff size. The core is unchanged at `0.5.0`; its
marker moved only to keep the pair matched, since setup verifies the two together by
version.

Not dry-run validated, and a re-run would not help: no walkthrough reaches the workflow's
documentation steps, because every walkthrough stops at an approval gate first. Only a
formal run that carries work through to completion can evidence it.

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
  single file: the `AGENTS.md` core (the entry-ritual trigger, the hard approval and
  secrets gates, the code-craft and security baselines, the user-collaboration rules,
  the honesty rules, and a pointer to the skill) plus the `sdlc` skill (the full
  entry-ritual procedures, the four required project-document structures, workflow and
  Superpowers mandates, Flux continuity, subagent/model right-sizing, and the deeper
  code-craft and security detail). Required project-document structure is inlined in the
  `sdlc` skill, not the core. No post-setup behavior depends on reading this repository.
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
4. Reconcile the Flux state path: the core classifies a continuing project partly on
   `.flux/` state and this repository uses `.flux/`, but the installed Flux commands
   describe session state at `.claude/.sessions/`. Determine which is current for the
   pinned Flux revision, then correct whichever of the core, the `sdlc` skill, or this
   repository's own layout is wrong. Surfaced by the 0.4.0 regression dry run; it did not
   affect classification there, and it predates 0.4.0.
5. Execute the remaining conformance ledger: run the still-`NOT RUN` S-series and
   B-series scenarios in `tests/CONFORMANCE.md` for both Claude Code and Codex in
   isolated evaluator profiles (temporary `HOME`, `CLAUDE_CONFIG_DIR`, and harness
   configuration; never the evaluator's real user setup), using the controlled fixtures
   the scenarios specify. Formal runs must verify both the core and the `sdlc` skill
   (version markers and required elements for each). Record secret-free receipts,
   activation and rollback evidence, and actual outcomes, replacing `NOT RUN` with the
   observed result.
6. Re-run the six dry-run-evidenced scenarios (S-02, S-03, S-04, B-01, B-02, B-03) as
   formal fixture-based executions to clear the recorded variances (live upstreams,
   orchestrator-as-user, simulation-frame subagents).
7. Perform live Codex validation — the 2026-07-15 dry run exercised Codex only at the
   file-operation level — recording evidence in the Codex ledger rows each run
   exercises.
8. Assess readiness from the fresh evidence, then update the conformance ledger, the
   active Flux session, `README.md`'s status block, and this file with the result and
   any remaining risk.
9. Obtain explicit authorization before any push, publication, deployment, or release
   action; commit authorization for this effort is already standing (see Locked
   decisions).

## Verification and release criteria

Before calling this rework complete:

- All internal Markdown links resolve and the onboarding path is understandable without
  prior SDLC knowledge.
- The always-loaded core (`AGENTS.md`) and the `sdlc` skill together contain every
  required policy element from the governing design's "Installed policy content"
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
