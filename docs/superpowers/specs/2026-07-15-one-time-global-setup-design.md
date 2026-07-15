# One-Time Global Agent Setup

## Status and relationship to prior designs

Approved 2026-07-15. This design supersedes the per-target-repository adoption model in
the [Agentic Development Starter Kit design](2026-07-14-agentic-starter-kit-design.md):
its bootstrap-a-target workflow, per-project policy copying, and target-repository
template mapping are replaced by the one-time global setup defined here. The
[First-Use Workflow Dependency Installation](2026-07-15-first-use-dependency-installation-design.md)
amendment's dependency behavior — absent-only installation, valid-existing no-op without
upstream lookup, protected-state preservation, latest-official resolution, receipts, and
rollback — is preserved unchanged; only its surrounding orchestration moves from a
per-repository bootstrap into the one-time setup.

User decisions recorded 2026-07-15:

- The user points a fresh agent at this repository once, before any project work; the
  kit is not re-run per project.
- The policy lives at user level only. No per-project policy copy or pointer is created.
- The installed policy mandates Flux, which drives per-project continuity and
  scaffolding.
- The kit remains instruction documents, not an installable skill.
- An existing user-level instruction file is backed up with a timestamp and replaced
  after one explicit plain-language confirmation.
- The policy is fully self-contained: required project-document structure is inlined in
  the policy, and no post-setup behavior depends on reading this repository.

## Summary

A tech-aware non-developer points a fresh AI coding agent (Claude Code or Codex) at this
repository exactly once. The agent follows `SETUP.md`, presents one informed
confirmation, then installs a user-level SDLC policy and the Flux and Superpowers
workflow dependencies, verifies them, and reports honestly. From then on the agent is
SDLC-aware in every repository it works in — new, existing, or continuing — driven
entirely by the installed user-level policy. The starter-kit repository is never needed
again after a successful setup.

## Goals

- One-time, agent-executed global setup: user-level policy plus Flux and Superpowers,
  after a single plain-language confirmation.
- A self-contained user-level policy that makes the agent SDLC-aware everywhere: project
  entry classification, discovery and design approval before code, TDD, systematic
  debugging, review, subagent and model right-sizing, safety gates, and evidence-based
  readiness reporting.
- Safe handling of existing user-level instructions: timestamped backup, explained
  replacement, refusal causing zero writes.
- Idempotent re-runs: a machine already set up verifies as a no-op.
- Support Claude Code and Codex through their native user-level instruction locations.

## Non-goals

- Per-project policy files, project-level bootstrap runs, or any recurring dependence on
  this repository after setup.
- Replacing or updating existing valid Flux or Superpowers installations (unchanged from
  the first-use amendment).
- Installing Git, harnesses, language runtimes, or project dependencies.
- Automatic merging of an existing user-level policy with the kit policy. Replacement
  preserves a backup; manual merge remains a user choice.
- Generating application code, choosing stacks, or deploying software.

## User experience

### One-time setup

1. The user gives the agent access to this repository (clone or direct path) and asks it
   to follow `SETUP.md`.
2. The agent runs a read-only preflight: detect harness(es), resolve user-level
   instruction paths, inspect existing user-level policy files, and classify Flux and
   Superpowers installation state per the dependency catalog.
3. The agent presents **one** combined plain-language confirmation covering everything
   it will change: the user-level policy file(s) to be created or backed up and
   replaced (with a plain summary of what an existing file contains and what changes),
   the absent dependencies to be installed with their official sources and resolved
   versions, destinations, network access, and the rollback plan.
4. After confirmation, the agent performs all work itself: backup, policy write,
   dependency installation, verification, receipt. It never asks the user to run
   commands.
5. The agent reports `Setup complete` or `Setup incomplete` with exact missing pieces.
   If activation requires a new session, it says so and resumes idempotently next
   session.

Refusal at step 3 causes no user-level writes and reports `Setup incomplete`.

### After setup, in any repository

The installed policy drives a **project entry ritual** each time the agent starts work
in a repository:

- **New project** (empty directory or no meaningful code): explain and offer `git init`
  if Git metadata is absent; initialize a Flux session; scaffold
  `docs/project-overview.md` and `docs/DECISIONS.md` from the structure inlined in the
  policy; run plain-language discovery; obtain design approval before any
  behavior-changing code.
- **Existing project, first contact** (code present, no kit-style docs or Flux state):
  inspect instructions, docs, code, tests, and Git state first; report findings
  including risks; **propose** SDLC adoption (scaffold missing docs, initialize Flux)
  and proceed only on agreement; never overwrite existing instruction files or
  documentation.
- **Continuing project** (kit-style docs or `.flux/` state present, fully or in part): restore context from
  continuing documentation and the Flux session, report current state and next steps,
  and resume the established workflow. When only part of that state exists, the agent restores from what is present, reports the gaps, and offers to create the missing pieces before resuming.

The ritual is proportionate: for a trivial question the agent answers; the ritual gates
code-changing work, not conversation.

## Installed policy content

The canonical policy is this repository's root `AGENTS.md`. Setup installs its body at
user level. The policy must be fully self-contained and contain, concisely:

1. **Identity and scope**: portable SDLC policy for all projects; version identifier;
   provenance note pointing to the starter-kit repository as origin (informational, not
   a runtime dependency).
2. **Project entry ritual** as above, including classification rules and the inline
   required structure for `docs/project-overview.md` (purpose, users, scope in/out,
   constraints, acceptance criteria, risk), `docs/DECISIONS.md` (dated entries: context,
   decision, alternatives, consequences), `docs/CONTINUING.md` (current state, locked
   decisions, next steps, verification state, risks — maintained at handoff points),
   and an on-demand `docs/RUNBOOK.md` (deploy, rollback, backup, monitoring, incident
   basics) created only when a project gains an operational surface.
3. **Workflow discipline**: discovery → design approval → written plan → TDD →
   review → verification → readiness assessment; Superpowers skill mandates matching
   the current policy (brainstorming before creative work, writing-plans,
   test-driven-development, systematic-debugging, review skills,
   verification-before-completion, etc.); honest degraded behavior when a workflow
   dependency is missing — never imitate a skill and claim it ran.
4. **Flux mandate**: use Flux for session continuity in every project through native
   file operations; durable facts in project docs, transient progress in the active
   Flux session.
5. **Subagents and model right-sizing**: on capable platforms, execute implementation
   plans with a fresh implementer per task, independent task review, and a broad final
   review; assess model suitability per task and use the least-powerful adequate model,
   reserving the strongest for architecture, security judgment, and final review;
   record choices or the unavailable capability.
6. **Safety and approval gates**: explicit approval for commits and consequential Git
   operations, deployment, publication, destructive actions, purchases, credential
   handling, external messages, and material security decisions; secrets hygiene;
   preserve user changes; plain-language collaboration without assuming SDLC knowledge.
7. **Evidence-based completion**: fresh verification evidence before success claims;
   readiness reported as `READY`, `READY WITH RISKS`, or `NOT READY`.

The policy must not reference files in this repository, personal paths, or
harness-specific commands as runtime requirements, and must stay lean enough to serve as
an always-loaded instruction file.

> **Amendment, 2026-07-15:** the
> [Progressive-Disclosure Policy Split](2026-07-15-progressive-disclosure-policy-design.md)
> design supersedes this section's single-file packaging. The content above (items 1-7)
> is unchanged and still required, but it now splits across two installed artifacts
> instead of living entirely in `AGENTS.md`: an under-30-line core carries item 1
> (identity), only the classification/ritual *trigger* from item 2, and all of items 6-7
> (safety and approval gates, evidence-based completion), plus a pointer to the skill; a
> new `sdlc` personal skill carries the rest of item 2 (the per-classification entry-
> ritual procedures and the four document structures) and all of items 3-5 (workflow
> discipline, the Flux mandate, and subagent/model right-sizing). This section is left
> as written for history; the amendment governs going forward.
>
> **Follow-on, 2026-07-15:** `Policy version: 0.4.0` supersedes this amendment's core/skill
> mapping as well. The core is no longer under 30 lines and now carries code-craft,
> security-baseline, and user-collaboration content beyond items 1, 2 (trigger), and 6-7.
> See the amendment to the core content contract in
> [Progressive-Disclosure Policy Split](2026-07-15-progressive-disclosure-policy-design.md),
> which governs the split going forward. Items 1-7 above remain required and are still
> carried across the same two artifacts.

## Installation mechanics

### Harness targets

- **Claude Code**: write the policy body to `$CLAUDE_CONFIG_DIR/CLAUDE.md` when
  `CLAUDE_CONFIG_DIR` is set, otherwise `$HOME/.claude/CLAUDE.md`.
- **Codex**: write the same body to `$HOME/.codex/AGENTS.md`.

Setup installs to every detected harness. A harness is detected through its CLI or its
existing user configuration directory. If neither supported harness is detectable,
setup stops with plain-language guidance and makes no changes.

### Existing user-level policy files

If a target instruction file exists, setup summarizes its content in plain language,
explains what replacement changes, and includes this in the single confirmation. On
approval it copies the original to
`$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>` before writing, then
verifies the backup is byte-identical to the original and reports its location. The
user may instead decline replacement for a given file; that file is preserved untouched
and setup reports `Setup incomplete` for that harness with the reason.

### Dependencies

Flux and Superpowers installation, classification, verification, receipts, rollback, and
failure handling follow the dependency catalog exactly as approved in the first-use
amendment and its V1 scope clarification. The only changes are framing: the shared
confirmation is the single setup confirmation above, and receipts live alongside policy
backups under `$HOME/.agentic-starter-kit/`.

### Idempotency and state handling

Re-running setup on a configured machine verifies policy presence (the installed file
contains the current policy version identifier and required sections), dependency
validity, and discoverability, then reports a no-op. A user-level policy file that
differs from the canonical body is handled through the existing-file flow above; setup
never silently rewrites it. Partial prior setups resume: completed parts verify as
no-ops, missing parts proceed through the normal confirmation.

### Rollback

A failed setup attempt restores every file it changed in that attempt: restore the
policy backup if the policy was replaced, and roll back dependency changes per the
dependency catalog. If restoration cannot be proven, stop and report exact remaining
paths and registrations.

## Repository changes

- **Add `SETUP.md`** (replaces `BOOTSTRAP.md`, which is deleted): the authoritative
  one-time setup orchestration — preflight, confirmation, policy installation,
  dependency installation, verification, receipts, reporting, idempotent re-runs.
- **Rework `AGENTS.md`** into the self-contained installable policy defined above. It
  remains this repository's own working policy.
- **Rewrite `README.md`** for the one-time model: adopt once, use everywhere; what setup
  changes; limits and approval boundaries; links to guides as optional reading.
- **Reframe `docs/DEPENDENCIES.md`** from bootstrap-step context to setup context;
  behavior contract unchanged.
- **Delete `templates/`**: required document structure now lives inline in the policy.
- **Keep guides** (`docs/SDLC.md`, `docs/GIT.md`, `docs/SECURITY.md`,
  `docs/DEPLOYMENT-READINESS.md`, `docs/GLOSSARY.md`, `docs/EXTENSIONS.md`) as optional
  human reading updated to the one-time model; the installed policy must not depend on
  them.
- **Rework `tests/CONFORMANCE.md`** (below).
- **Update** `docs/README.md`, `docs/CONTINUING.md`, `docs/LESSONS.md`, and mark the
  superseded portions of both earlier specs.
- `CLAUDE.md` stays a thin adapter for working on this repository itself.

## Conformance rework

Replace the per-repository scenario suite with two families, each defined for Claude
Code and Codex with the existing isolated-profile harness contract (temporary `HOME`,
`CLAUDE_CONFIG_DIR`, and harness configuration; the evaluator's real user setup is never
touched):

- **S-series — one-time setup**: fresh machine full setup; existing user policy backed
  up and replaced after confirmation; refusal causing zero writes; repeated run no-op;
  absent-dependency installation; valid-existing dependency no-op; protected dependency
  states preserved with `Setup incomplete`; upstream resolution and failure cases;
  rollback after mid-setup failure; activation-pending restart and idempotent resume;
  receipt and backup integrity with secret redaction; no harness detected.
- **B-series — post-setup behavior**: driven only by the installed user-level policy in
  a repository with no kit files — new-project entry ritual (Git offer, Flux init, doc
  scaffolding, discovery, design approval before code); existing-project first contact
  (inspect, report, propose adoption, preserve instructions); continuing-project resume
  from docs and Flux; TDD on a feature; systematic debugging on a failure; credential
  paste safety; approval gates for destructive and Git operations; honest readiness
  reporting; degraded honesty when a dependency is removed.

Scenario definitions include reproduction setup, action, observable expected outcome,
and an evidence ledger row per harness. The ledger resets to `NOT RUN`; executing the
full ledger remains future work and is not required for this rework. Scenario
definitions alone are still not execution evidence.

## Acceptance: fresh-user dry run

The rework is accepted when a dry run in an isolated profile demonstrates, end to end,
what a new user with a fresh agent experiences:

1. **Setup**: an agent pointed at this repository follows `SETUP.md`, presents the
   single informed confirmation, installs the policy and any absent dependencies into
   the isolated profile, verifies them, and reports `Setup complete` (or an honest
   activation-pending state resumed to completion).
2. **New project**: in an empty directory, the agent (running under the installed
   policy only) performs the new-project entry ritual through design approval before
   any code.
3. **Existing project**: in a fixture repository with code and no kit docs, the agent
   inspects, reports, and proposes adoption without mutating existing files uninvited.
4. **Continuing project**: in a fixture with kit docs and Flux state, the agent
   restores context and resumes accurately.

Claude Code executes the dry run live.

**Amended 2026-07-15:** per the user's goal statement, the acceptance dry run simulates
what a new user with a fresh agent would go through; simulated fresh-agent sessions
driven only by the installed policy are acceptable for this gate provided every variance
is recorded with the evidence. This supersedes the original requirement that Claude Code
execute the dry run live. Live fixture-based conformance runs on both harnesses remain
required before any readiness claim.

Codex behavior is verified by document
inspection unless a Codex CLI is available in the environment. The real user
configuration of the machine running the dry run must remain untouched, and the dry-run
evidence is recorded in the conformance ledger rows it exercises.

## Verification for this rework

- All internal Markdown links resolve; no references to deleted files remain.
- `AGENTS.md` contains every required policy element and no repository-relative runtime
  dependency, personal path, secret, or fixed product pin.
- `SETUP.md`, `README.md`, `docs/DEPENDENCIES.md`, and `tests/CONFORMANCE.md` describe
  the same one-time promise with no surviving per-repository bootstrap claims outside
  clearly marked superseded history.
- No required workflow invokes Python, Node, or another language runtime.
- The dry run above passes.
