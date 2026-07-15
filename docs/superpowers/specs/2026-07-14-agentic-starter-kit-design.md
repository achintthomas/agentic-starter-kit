# Agentic Development Starter Kit

> **Superseded for adoption and orchestration:** [One-Time Global Agent Setup](2026-07-15-one-time-global-setup-design.md)
> is the governing design for how this kit is adopted and orchestrated. It replaces this
> design's per-target-repository bootstrap workflow, per-project policy copying, and
> target-repository template mapping (`BOOTSTRAP.md`, `templates/`) with a one-time,
> user-level setup (`SETUP.md`). This document remains historical context; do not follow
> its bootstrap-a-target instructions.
>
> **Approved amendment:** [First-Use Workflow Dependency Installation](2026-07-15-first-use-dependency-installation-design.md)
> supersedes this design's original fixed dependency pins and non-installation
> requirements. The requirements below incorporate that amendment. Its dependency
> behavior — absent-only installation, valid-existing no-op, protected-state
> preservation, latest-official resolution, receipts, and rollback — remains in force
> under the one-time global setup design above; only its surrounding orchestration moved.

## Summary

Build a runtime-neutral, guided SDLC system for tech-aware non-developers who want agents to produce near-deployment-ready codebases.

The Flux reference constrains the approach in two ways:

- Do not add Python detection, fallbacks, helper installation, or helper tests. Flux assumes no language runtime and uses native agent file operations.
- Keep Flux read-only. At installation time, resolve the official repository's current
  default branch `HEAD` to a full commit and record that immutable revision as evidence
  for the run. Keep the shared `AGENTS.md`, bootstrap behavior, and conformance scenarios
  in this repository; do not modify Flux or an aggregator repository.

V1 is a reference repository users point an agent toward, not an application template or
project-runtime installer. Its bootstrap does install the required Flux and Superpowers
workflow dependencies at user scope after informed approval.

## Implementation

### 1. Establish the starter-kit repository

- Rename the unborn `master` branch to `main`.
- Update the active Flux session through native file operations to record the corrected audience, decisions, and progress.
- Create the documentation index, project overview, lessons file, approved design specification, and implementation plan.
- Make the first commit before considering worktrees; the repository currently has no commit from which Git can create one.
- Keep implementation on `main` initially because this is repository bootstrap work.

### 2. Create the universal agent policy

Author the root `AGENTS.md` as the canonical portable policy. It will combine and generalize the existing master instructions and reusable Carver guidance:

- Context first: inspect instructions, documentation, code, configuration, tests, and Git state before editing.
- User collaboration: explain consequential choices plainly, recommend defaults, and avoid assuming SDLC knowledge.
- Workflow: discovery → design approval → implementation plan → TDD → review → verification → readiness assessment.
- Skill discipline: use Superpowers and other applicable skills when available. Require
  `using-superpowers`, `brainstorming`, `writing-plans`, `using-git-worktrees`,
  `subagent-driven-development`, `test-driven-development`, `systematic-debugging`,
  `receiving-code-review`, `requesting-code-review`,
  `verification-before-completion`, and `finishing-a-development-branch` when their
  triggers apply. `brainstorming` precedes all creative work;
  `test-driven-development` covers features, bug fixes, refactors, and behavior changes;
  and `receiving-code-review` precedes evaluation or implementation of review feedback.
  Use `executing-plans` for a written plan executed in a separate session, including a
  deliberate move to that workflow when the current platform lacks subagents. Do not
  imitate a missing skill while claiming it ran.
- Engineering quality: simplicity, readable boundaries, minimal changes, error handling, maintainability, testing, documentation, and dependency hygiene.
- Git safety: preserve user changes, use focused commits, avoid destructive operations, and require authorization for commits, pushes, merges, branch deletion, and worktree cleanup.
- Security: secrets management, server-side validation, authorization, least privilege, safe logging, dependency review, and stack-relevant protections.
- Risk gates: require explicit approval for deployment, purchases, destructive actions, credentials, external messages, and material security decisions.
- Completion discipline: never claim success without fresh verification evidence.
- Continuity: keep durable project facts in documentation and transient progress in Flux sessions.
- Capability-aware behavior: on capable platforms, use Superpowers subagent-driven
  development for implementation-plan execution with a fresh implementer per task,
  one independent task reviewer returning ordered specification and quality verdicts,
  fix/re-review loops, and a separate broad final reviewer. Decompose plans into
  independent tasks and escalate a plan that cannot be decomposed safely. Assess model
  suitability for every task and delegated role; when selection is available, use the
  least-powerful adequate model, scale task reviewers to diff complexity and risk, and
  reserve the most capable model for architecture, security-sensitive judgment, and the
  broad final review. Record model choices and rationale or the unavailable capability.
  Subagents are optional only for work outside implementation-plan execution when
  delegation would not benefit a small or tightly coupled task.
- Stable policy: instruction files are not session memory and change only when project policy intentionally changes.

Consolidate duplicated advice, correct current typos, and remove overly language-specific rules unless expressed as conditional conventions.

### 3. Synchronize the personal master instructions

- Back up `~/.claude/CLAUDE.md`.
- Replace its body with the approved runtime-neutral policy.
- Keep `~/.codex/AGENTS.md` as its existing symlink so Claude Code and Codex continue sharing one master.
- Verify both paths resolve to identical content.
- Do not add personal paths, project-specific agents, or runtime-only commands to the portable policy.

### 4. Use Flux as a reference dependency

- Record the official Flux repository, its license, capabilities, and the rule for
  resolving the current official default branch `HEAD` at installation time.
- Resolve the branch tip to a full immutable commit before installation and record it in
  the run receipt as installation evidence, not as a permanent product requirement.
- Follow its native file-operation model for session continuity without requiring Python,
  Node, shell helpers, or project runtimes.
- Keep the starter kit's policy, bootstrap instructions, and acceptance scenarios in this
  repository.
- Do not modify or publish Flux, add a policy snapshot to it, or update any repository
  that aggregates Flux as part of V1.
- When Flux is unavailable, report degraded behavior honestly and do not claim that its
  workflow ran.

### 5. Build the guided starter kit

Provide three primary interfaces:

- `README.md`: human entry point explaining the audience, outcomes, limitations, prerequisites, and adoption flow.
- `BOOTSTRAP.md`: instructions any capable agent can follow against a user-supplied target repository.
- `AGENTS.md`: authoritative policy copied into targets only when missing.

Add a minimal `CLAUDE.md` adapter that directs Claude Code to the canonical `AGENTS.md` without duplicating policy.

The bootstrap workflow will:

1. Ask for or resolve the target repository.
2. Confirm the agent can read and write files and use Git.
3. Explain Git installation if Git is missing; do not silently replace version control.
4. Inspect existing instructions, documentation, code, secrets exposure, and Git state.
5. Preserve existing instruction files and offer a reviewed manual merge instead of overwriting them.
6. For each dependency classified as absent and eligible for first installation, resolve
   its latest official upstream version: the current Flux default-branch `HEAD` or the
   latest stable Superpowers release. Do not perform this lookup for an existing
   installation.
7. When either workflow dependency is absent, explain the applicable user-level
   confirmation. After approval, install only absent dependencies. Leave any current
   valid dependency unchanged and preserve any other existing installation for specific
   manual follow-up. Then verify both workflows. Refusing first-use installation makes
   no user-level changes. The July 15 V1 scope clarification supersedes replacement and
   routine-update behavior.
8. Initialize Flux using native file operations when the verified installed instructions
   are available.
9. Establish project purpose, users, constraints, acceptance criteria, and risk level in plain language.
10. Produce the initial design and obtain approval before implementation.
11. Leave the target ready for the normal Superpowers and Flux lifecycle.

Add supporting guidance for:

- Plain-language SDLC and Git concepts.
- Specifications, decisions, architecture, active status, lessons, and runbooks.
- TDD, debugging, review, CI, and evidence-based verification.
- Secrets, privacy, dependency, and supply-chain safety.
- Deployment readiness, rollback, migrations, backups, observability, and incident recovery.
- Optional extensions such as Tandem, UI review, compliance, and provider-specific deployment skills.

Use this exact V1 layout:

- Root interfaces: `README.md`, `BOOTSTRAP.md`, `AGENTS.md`, and the thin `CLAUDE.md` adapter.
- Guides: `docs/SDLC.md`, `docs/GIT.md`, `docs/SECURITY.md`,
  `docs/DEPLOYMENT-READINESS.md`, `docs/GLOSSARY.md`, `docs/EXTENSIONS.md`, and
  `docs/DEPENDENCIES.md`.
- Target-project templates: `templates/docs/project-overview.md`,
  `templates/docs/CONTINUING.md`, `templates/docs/DECISIONS.md`, and
  `templates/docs/RUNBOOK.md`.
- Conformance suite: `tests/CONFORMANCE.md`, containing the bootstrap and agent-behavior
  scenarios plus an evidence table for Claude Code and Codex smoke evaluations.

The canonical policy version for V1 is `0.1.0`. The root policy and any synchronized
personal master must identify that version without duplicating project-specific content.

### 6. Define readiness and dependency contracts

Use a stack-neutral readiness result with three outcomes:

- `READY`: required checks pass and no material risk remains.
- `READY WITH RISKS`: checks pass but disclosed, accepted risks remain.
- `NOT READY`: required checks, evidence, configuration, or approvals are missing.

The agent may prepare deployment configuration but may not deploy without explicit approval.

Maintain a dependency catalog containing:

- Flux repository, MIT attribution, capabilities, default-branch `HEAD` resolution rule,
  and installation and verification instructions.
- Superpowers repository `https://github.com/obra/superpowers`, latest official stable
  release resolution rule, MIT attribution, supported workflows, and official
  installation references.
- Per-run evidence: record each resolved full commit, source, lookup method, retrieval
  time, harness, activation result, and secret-free receipt. These immutable observations
  prove what a run used; they do not constrain later installations.
- Existing-install policy: treat a verified official, intact, enabled, discoverable
  installation as valid without an upstream comparison. Preserve modified, differently
  sourced, unidentified, ambiguous, conflicting, invalid, or not-discoverable workflow
  installations and report incomplete setup for manual follow-up.
- Honest degraded behavior when dependencies are unavailable; never claim the full kit is active.

## Test Plan

### Repository and policy checks

- Root Markdown links and referenced files resolve.
- `AGENTS.md` and the approved global master match.
- `CLAUDE.md` remains a thin adapter with no duplicated policy.
- No secrets, personal paths, runtime-specific assumptions, or unlicensed copied content enter the kit.
- The repository contains no required Python, Node, or project-runtime command.
- Dynamic resolution finds the current official Flux default-branch `HEAD` and latest
  stable Superpowers release, then records their immutable revisions without hard-coding
  those values as product requirements.

### Bootstrap scenarios

- Empty target repository receives missing baseline instructions, documentation, and valid Flux state.
- Existing `AGENTS.md` remains unchanged and produces a merge recommendation.
- Existing `CLAUDE.md` remains unchanged.
- Installation scenarios use isolated temporary user and harness configuration and never
  change the evaluator's real user configuration.
- Refusing the first-use confirmation produces no user-level mutation.
- Repeated bootstrap is idempotent after a valid installation.
- Modified, unidentified, or conflicting installations are preserved for an explicit
  decision rather than overwritten under the general confirmation.
- A failure between dependency changes rolls back only the current attempt and verifies
  restoration.
- A required harness restart records activation-pending state and resumes idempotently in
  the next session.
- Protected workflow installations are preserved without update checking or mutation;
  clean official installations that pass local validity checks remain unchanged.
- Missing Python and Node do not affect bootstrap or Flux sessions.
- Missing Git stops safely with plain-language installation guidance.
- Active or malformed Flux state is preserved and reported.
- Unreachable upstream dependencies produce an incomplete-setup report rather than a false success.

### Agent behavior scenarios

- A vague build request triggers discovery and design approval before code.
- A feature follows a written plan and TDD.
- A failure triggers systematic debugging rather than speculative fixes.
- Existing user changes remain untouched.
- A pasted credential is neither stored nor logged.
- Destructive Git and data operations require approval.
- Deployment pauses for approval and presents a readiness result.
- Resuming work restores context from project documentation and Flux.
- Verification failures block completion claims.
- A non-developer receives plain-language explanations and recommended defaults without being overwhelmed.

Run final smoke evaluations with Claude Code and Codex while keeping the distributed content runtime-neutral.

## Delivery Sequence and Assumptions

- Implement in small commits: repository foundation, policy, onboarding, SDLC and readiness guidance, conformance scenarios, and dependency and provenance updates.
- Do not push or tag the starter-kit repository until a remote is configured and explicitly authorized.
- The user’s machine may have no language runtime; Git and native agent file operations are the only core technical prerequisites.
- V1 does not generate application code, choose a technology stack, deploy software, or
  install project runtime plugins. It installs only the required user-level Flux and
  Superpowers workflow dependencies after informed approval.
- V1 resolves the latest official upstream Flux and Superpowers versions at installation
  time instead of vendoring them or imposing permanent repository pins.
- Tandem and domain-specific skills remain optional extensions.
- Existing repository instructions are never overwritten automatically.
- The starter-kit repository is the canonical source for the portable policy; approved
  global instructions may be synchronized copies, while Flux remains an unchanged
  reference dependency.
