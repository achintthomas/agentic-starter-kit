# Continuing the Agentic Starter Kit

Start here when resuming this project. Read both the approved
[Agentic Development Starter Kit](superpowers/specs/2026-07-14-agentic-starter-kit-design.md)
design and its approved
[First-Use Workflow Dependency Installation](superpowers/specs/2026-07-15-first-use-dependency-installation-design.md)
amendment, which supersedes the original fixed-pin and non-installation requirements.
Its latest 2026-07-15 V1 scope clarification also supersedes the amendment's earlier
existing-install replacement, evaluator-age classification, and later-update provisions.

## Current state

The documentation implementation of the approved first-use-only dependency installation
plan is complete on `main` at `71b9285`, but it is uncommitted. The worktree has 12
modified tracked files and two approved untracked artifacts: the 2026-07-15 installation
design and implementation plan. Treat all existing changes as user work; this handoff
update does not imply that only this file belongs to the current effort.

The product is a runtime-neutral SDLC starter kit for tech-aware non-developers who use AI coding agents. It is not an application template and must not assume what users want to build.

The implemented documentation specifies absent-only Flux and Superpowers installation
after one informed confirmation. A locally valid existing installation is a no-op with
no upstream lookup. Invalid, modified, conflicting, ambiguous, differently sourced, or
not-discoverable installations are preserved for manual follow-up. Native Codex and
Claude provenance surfaces are used, upstream versions are resolved dynamically without
fixed product pins, and V1 does not replace or routinely update existing installations.

Fresh static verification passed: `git diff --check`; 24 Markdown files; 68 local links
with none broken; 36 conformance scenario definitions and 36 ledger rows; and all 72
Claude Code and Codex ledger cells still `NOT RUN`. No evidence files, secrets, personal
paths, or fixed product pins were found. The broad final review returned `APPROVED` with
no Critical or Important findings.

No conformance scenario or harness smoke evaluation was executed. No commit, push,
personal-profile mutation, or upstream mutation occurred. The repository remains
`NOT READY` until the remaining approvals and runtime evidence below are complete.

Verified reference groundwork:

- Flux `2b90b56` — session management was rewritten to use native agent file operations, with no Python or other language-runtime dependency.

Flux and `carver-tools` are not implementation targets for this repository. Do not
modify, commit, or publish either of them as part of starter-kit V1.

The historical Flux session for this design is [agentic-ai-starter-kit](../.flux/sessions/2026-07-14-122225-agentic-ai-starter-kit.md). Treat it as session history; use this file and both approved designs as the durable sources of truth.

## Locked decisions

- The audience is tech-aware non-developers who need an agent to teach and enforce basic SDLC practices.
- The kit is stack-neutral and supports any kind of software project.
- `AGENTS.md` is the canonical portable policy; `CLAUDE.md` is a thin adapter and must not duplicate it.
- Git plus native agent file operations are the only core technical prerequisites. Assume Python, Node, and project-specific runtimes are unavailable.
- Flux manages repository context and session continuity. Superpowers governs design, planning, TDD, debugging, review, and verification.
- On capable platforms, implementation plans use Superpowers subagent-driven development
  with a fresh implementer, one independent task reviewer returning ordered specification
  and quality verdicts, and a separate broad final review. Every task receives a model-
  suitability assessment and uses the least-powerful adequate model when selection is
  available; task reviewers scale to diff risk and the broad final review uses the most
  capable available model.
- For an absent dependency only, resolve the latest official upstream version: the
  current Flux default-branch `HEAD` or the latest stable Superpowers release. Record the
  resolved immutable revision as evidence for that run, not a permanent product pin.
- Treat a locally verified official, intact, enabled, discoverable installation as valid
  and unchanged without an upstream lookup, even if its revision is historically older.
- After one informed user-level confirmation, the agent performs installation and
  verification of absent Flux and Superpowers workflow dependencies. It preserves any
  modified, differently sourced, unidentified, ambiguous, conflicting, invalid, or
  not-discoverable installation for manual follow-up; V1 does not replace or update it.
- Flux and any repository that aggregates it are read-only references; starter-kit policy
  and bootstrap behavior remain in this repository.
- Existing project instructions are never overwritten or automatically merged.
- The agent must get design approval before implementation and explicit approval before deployment, destructive actions, purchases, credential handling, or material security decisions.
- Completion and deployment-readiness claims require fresh evidence. Readiness is reported as `READY`, `READY WITH RISKS`, or `NOT READY`.
- V1 does not generate application code, choose a technology stack, install project
  runtime plugins, or deploy software.

## Exact next-session steps

1. Read this file, both approved designs linked above, the
   [documentation index](README.md), and [lessons](LESSONS.md).
2. Inspect `git status`, confirm `main` still starts from `71b9285`, and review the full
   uncommitted diff. Preserve all existing worktree changes.
3. Obtain approval for the canonical policy. Separately obtain approval before any
   personal policy synchronization; back up and verify supported instruction paths if
   that synchronization is approved.
4. Execute all 72 Claude Code and Codex conformance ledger cells in isolated evaluator
   profiles. Record secret-free receipts, activation and rollback evidence, and actual
   outcomes in the [conformance specification](../tests/CONFORMANCE.md).
5. Run and record the separate Claude Code and Codex smoke evaluations.
6. Assess readiness from the fresh evidence, then update the conformance ledger, active
   Flux session, and durable documentation with the result and any remaining risk.
7. Obtain explicit authorization before creating commits. Obtain separate permission
   before any push, publication, deployment, or release action.

## Verification and release criteria

Before calling V1 complete:

- All internal Markdown links resolve and the onboarding path is understandable without prior SDLC knowledge.
- The canonical `AGENTS.md` and any approved personal master copy match; Flux is not a
  policy distribution target.
- `CLAUDE.md` remains a thin adapter with no copied policy.
- No required workflow invokes Python, Node, or another language runtime.
- No secrets, personal paths, stale project-specific rules, or unlicensed copied content are present in the distributed policy, adapters, or bootstrap guidance.
- Flux and Superpowers resolve from their official latest-version policies, with license,
  immutable revision, retrieval, installation, receipt, and verification evidence.
- Every conformance ledger row contains separately captured Claude Code and Codex
  evidence; scenario definitions alone are not execution evidence.
- Bootstrap scenarios pass for an empty repository, existing instruction files, repeated
  initialization, missing Git, unavailable upstream dependencies, active or malformed
  Flux state, refusal without mutation, conflict preservation, rollback, restart/resume,
  and observable native provenance.
- Installation receipts and activation evidence prove both workflow dependencies are
  available without exposing credentials or altering an evaluator's real user setup.
- Behavior scenarios demonstrate discovery before code, design approval, TDD, systematic debugging, preservation of user changes, safe credential handling, approval gates, session recovery, and evidence-based completion.
- Claude Code and Codex smoke evaluations pass while the distributed policy remains runtime-neutral.
- The final worktree is reviewed, documentation reflects actual behavior, and any remaining risk is explicitly recorded.

Do not deploy, tag, or publish a release merely because the documents exist. The implementation and conformance evidence must be complete.
