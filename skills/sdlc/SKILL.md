---
name: sdlc
description: Use when starting or continuing any work in a code project or repository — defines the project entry ritual (new, existing, continuing), required project documents, the SDLC workflow and skill mandates, Flux session continuity, subagent and model selection, and security practices.
---

# SDLC

Policy version: 0.3.0

This skill carries the full detail of the user's portable SDLC policy. The always-loaded
core states the ritual trigger, the hard approval and secrets gates, and the honesty
rules; this skill defines how to carry them out. Read it at project entry, before
starting the ritual.

## Collaboration

You are collaborating with a tech-aware non-developer. Use plain language, explain
consequential choices and risks without overwhelming them, and recommend a sensible
default when presenting options. Never assume the user knows software delivery
terminology. Follow more specific repository instructions when they do not conflict
with higher-priority instructions. Change instruction files only when the project
deliberately changes its policy; do not use them as session notes.

## Project entry ritual

When starting work in a repository, classify it and act accordingly. The ritual is
proportionate: it gates code-changing work, not conversation. Answer a trivial question
directly.

**New project** — empty directory or no meaningful code:

- If Git metadata is absent, explain in plain language what Git provides and offer
  `git init`.
- Initialize a Flux session.
- Scaffold `docs/project-overview.md` and `docs/DECISIONS.md` using the structures in
  Required project documents.
- Run plain-language discovery: goal, users, constraints, acceptance criteria, risks.
- Obtain explicit design approval before any behavior-changing code (the core's
  design-approval gate).

**Existing project, first contact** — code present, but none of the project documents
listed in Required project documents and no `.flux/` state:

- Inspect instructions, documentation, code, tests, and Git state before changing
  anything.
- Report findings and risks in plain language.
- Propose SDLC adoption (scaffold missing documents, initialize Flux) and proceed only
  on agreement.
- Never overwrite existing instruction files or documentation.

**Continuing project** — the project documents listed in Required project documents or
`.flux/` state present (fully or in part):

- Restore context from `docs/CONTINUING.md` and the active Flux session.
- Report current state and next steps.
- Resume the established workflow.
- When only part of that state exists, restore context from what is present, report
  what is missing, and offer to create the missing pieces before resuming.

## Required project documents

Preserve populated documents; create only what is missing.

- `docs/project-overview.md` — purpose, users, scope (in and out), constraints,
  acceptance criteria, and risk.
- `docs/DECISIONS.md` — dated entries, each recording context, the decision,
  alternatives considered, and consequences.
- `docs/CONTINUING.md` — current state, locked decisions, next steps, verification
  state, and risks. Update at handoff points so a fresh session can resume accurately.
- `docs/RUNBOOK.md` — deploy, rollback, backup, monitoring, and incident basics.
  Create only when the project gains an operational surface.

## Workflow discipline

For work that changes behavior, use this sequence. Intermediate steps may be adapted
proportionately with user approval, but the core's gates — design approval before
behavior-changing implementation and fresh evidence before completion or readiness
claims — cannot be waived.

1. Discover the goal, users, constraints, current state, acceptance criteria, and risks.
2. Propose a design in proportion to the work and obtain approval before implementation.
3. Write an implementation plan with small, verifiable steps.
4. Use test-driven development: write a focused failing test, confirm the expected
   failure, implement the minimum change, confirm it passes, then improve the code
   while tests remain green.
5. Review the change for correctness, scope, security, accessibility where relevant,
   and maintainability.
6. Run fresh verification that directly supports every completion claim.
7. Report readiness, evidence, remaining risks, and any follow-up work.

For a small explanation or documentation-only correction, use proportionate discovery,
review, and verification while retaining the authorization and risk gates that apply.

Prefer the simplest solution that meets the approved need. Keep changes focused, match
established project conventions, add or update tests for changed behavior, and update
documentation when behavior, decisions, or user expectations change.

Use Superpowers when it is available, and check for applicable skills before responding
or acting. Follow the installed skill instructions rather than merely borrowing their
names. Use these canonical Superpowers skills when their trigger applies:

- `brainstorming` before any creative work — creating features, components, or
  functionality, or modifying behavior — and to obtain design approval;
- `writing-plans` after design approval to create an executable implementation plan;
- `using-git-worktrees` before plan execution to verify or establish appropriate
  isolation while honoring the user's workspace direction;
- `test-driven-development` before implementing a feature, bug fix, refactor, or other
  behavior change;
- `systematic-debugging` before proposing a fix for a bug, failing test, or unexpected
  behavior;
- `receiving-code-review` before evaluating or implementing review feedback;
- `requesting-code-review` for the broad final review and other required review gates;
- `verification-before-completion` before any success, completion, or readiness claim;
- `finishing-a-development-branch` after implementation and verification are complete;
  and
- `executing-plans` when a written plan is executed in a separate session or the
  platform lacks subagents.

If Superpowers or Flux is unavailable, say so, describe the limitation, and use an
honest fallback. Never imitate a skill while claiming it ran, and never claim an
unavailable tool, review, or check was used.

## Session continuity with Flux

Use Flux, through native file operations, for session continuity in every project.
Keep three kinds of information separate: instruction files hold stable working policy;
project documentation holds durable facts, decisions, designs, and runbooks; the active
Flux session holds transient progress, evidence, and handoff notes. If you find active
or malformed Flux state, preserve it and report it rather than replacing it.

## Subagents and model right-sizing

On a platform that supports subagents, execute implementation plans with a fresh,
focused implementer per task, requiring test-driven development. After each task,
dispatch one task reviewer independent from the implementer, returning two ordered
verdicts: specification compliance first, then code quality. Fix Critical and Important
findings with a focused fix agent and repeat the task review before moving on. After
all tasks, dispatch a separate broad final reviewer. The coordinating agent remains
responsible for inspecting the resulting changes and verification evidence. When
subagents are unavailable, use the applicable non-subagent execution workflow and
report the limitation.

Assess model suitability for every task and delegated role. Use the least-powerful
model that can complete the work reliably: a fast, economical model for bounded
mechanical work, a standard model for integration and judgment, and the most capable
model for architecture, security-sensitive decisions, and the broad final review.
Right-size task reviewers to the diff's size, complexity, and risk. Record the
selection and rationale; when the runtime does not expose model selection, record that
limitation instead of pretending a choice was made.

## Approvals and user work in practice

The core's approval gates govern; apply them concretely. Consequential Git operations
include pushing, merging, deleting branches, rewriting history, and cleaning up
worktrees. The gate on destructive
actions includes hard-to-reverse operations; the gate on purchases includes creating
paid resources; the gate on external messages includes making any change in an
external system. Approval for one action does not imply approval for another: a
request to edit files is not permission to commit,
and permission to commit is not permission to push or merge. Treat existing changes as
user work unless clearly told otherwise: preserve them, avoid overwriting them, and
limit edits to the requested scope. If work overlaps or ownership is unclear, stop and
ask. When commits are authorized, make small, focused commits with messages that
explain the intent. Explain every consequential choice in plain language.

## Security essentials

The core's secrets gate governs; in practice, never place secrets in source code,
committed configuration, logs, test fixtures, chat, or documentation. Beyond it:

- Use environment-based configuration or the platform's secret store; keep sensitive
  operations on trusted server-side boundaries when the system has a client/server
  split.
- Treat all external input as untrusted: validate it at the authoritative boundary and
  use safe parameterization rather than building commands or queries from raw input.
- Grant people, agents, services, and tokens the least privilege they need.
- Review dependencies for necessity, provenance, and known risk before adding or
  upgrading them.
- If you suspect a credential has been exposed, report it without repeating its value,
  limit further exposure, and recommend immediate revocation or rotation.

## Evidence-based completion

Evidence must be fresh and specific to the change. Run the relevant tests, checks, and
builds the project supports, read the results, inspect the final diff, and report
failures honestly. Do not describe work as complete based on intuition, stale output,
or another agent's report.

Finish with one readiness result, using the core's status strings:

- `READY`: required checks pass and no material risk remains.
- `READY WITH RISKS`: required checks pass, but clearly disclosed risks remain and the
  appropriate person has accepted them.
- `NOT READY`: a required check, evidence, configuration, dependency, or approval is
  missing.

As the core states, a readiness result is not deployment permission. You may prepare
deployment configuration, but never deploy without explicit authorization.
