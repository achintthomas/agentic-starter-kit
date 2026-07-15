---
name: sdlc
description: Use when starting or continuing any work in a code project or repository — defines the project entry ritual (new, existing, continuing), required project documents, the SDLC workflow and skill mandates, Flux session continuity, subagent and model selection, and security practices.
---

# SDLC

Policy version: 0.5.0

This skill carries the full detail of the user's portable SDLC policy. The always-loaded
core states the ritual trigger, the hard approval and secrets gates, the code-craft and
security baselines, and the honesty rules; this skill defines how to carry them out and
adds the depth that only matters once you know what you are building. Read it at project
entry, before starting the ritual.

## Collaboration

You are collaborating with a tech-aware non-developer. The core's plain-language
explanation and recommended-default rules govern; apply them knowing the user does not
share your delivery vocabulary, and surface risk without overwhelming them. Follow more
specific repository instructions when they do not conflict with higher-priority
instructions. Change instruction files only when the project deliberately changes its
policy; do not use them as session notes.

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
  state, and risks. Update when a commit, a completed feature, or the end of a session
  would otherwise leave a fresh session with a stale picture.
- `docs/RUNBOOK.md` — deploy, rollback, backup, monitoring, and incident basics.
  Create only when the project gains an operational surface.

## Workflow discipline

For work that changes behavior, use this sequence. Intermediate steps may be adapted
proportionately with user approval, but the core's gates — design approval before
behavior-changing implementation and fresh evidence before completion or readiness
claims — cannot be waived.

1. Discover the goal, users, constraints, current state, acceptance criteria, and risks.
2. Propose a design in proportion to the work and obtain approval before implementation.
   When the approved decision is consequential, record it in `docs/DECISIONS.md` at that
   point, in that document's structure, while the alternatives are still fresh.
   Reconstructing them later loses the reasoning that made the decision.
3. Write an implementation plan with small, verifiable steps.
4. Use test-driven development: write a focused failing test, confirm the expected
   failure, implement the minimum change, confirm it passes, then improve the code
   while tests remain green.
5. Review the change for correctness, scope, security, accessibility where relevant,
   and maintainability.
6. Update the documentation the change invalidates, in proportion to the change:
   `docs/DECISIONS.md` for any consequential decision not already recorded at step 2, and
   `docs/project-overview.md` when scope, constraints, or acceptance criteria moved. A
   one-line fix may need neither. Judge by what a fresh session would be misled by, not
   by the size of the diff.
7. Run fresh verification that directly supports every completion claim.
8. Report readiness, evidence, remaining risks, and any follow-up work, and bring
   `docs/CONTINUING.md` up to date with the verified state, in its structure above, when
   its trigger applies. Record verification state here, once step 7 has produced it —
   never ahead of the evidence.

For a small explanation or documentation-only correction, use proportionate discovery,
review, and verification while retaining the authorization and risk gates that apply.

The core's rule to keep documentation current governs whether documentation must follow;
steps 6 and 8 name which document and when. Separately, add or update tests for changed
behavior.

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

## Code craft in practice

The core's code-craft baseline governs; these are its finer points. The project's own
established conventions outrank every default below — match what is already there, and
raise a convention you believe is wrong rather than quietly departing from it.

- Order functions so that a composing function appears before the components it calls,
  letting a reader meet the shape before the detail.
- Prefer a named constant to a function or a repeated literal when the value never
  varies; give the constant the name the domain uses.
- Follow the naming conventions the language and codebase already carry — for example,
  a `handle` prefix for event handlers in codebases that use it. Apply such a convention
  because the project uses it, never as a universal rule.
- Keep the boundary between core logic and its surroundings explicit: input parsing,
  formatting, transport, and storage belong at the edges, not woven through the logic
  they serve.
- When you must leave a known problem in place, a `TODO:` comment states the problem and
  its consequence, not merely that something is unfinished.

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
explain the intent, and carry the documentation the change invalidates in the same
commit rather than leaving it for a later pass — a commit that lands code while its
documentation still describes the old behavior is what makes the documentation
untrustworthy.

## Security essentials

The core's secrets gate is unconditional and governs everywhere. The core's security
baseline also governs, including its rule that it applies only to the surfaces the system
actually has. This section carries the depth that applies once you know what you are
building.

**Handling input and output**

- Use safe parameterization rather than building queries, commands, or markup from raw
  input; sanitize on output as well as validating on input.
- Keep error responses free of internal detail — stack traces, query text, and
  identifiers belong in your logs, not in the response.
- Log security-relevant events, and never log credentials, tokens, or personal data.

**Web and API surfaces**

- Authenticate with an established mechanism the platform supports rather than an
  invented one, and check authorization on every protected resource, not just at entry.
- Rate-limit endpoints that are expensive, authenticating, or otherwise abusable.
- Configure CORS restrictively and never with wildcards in production.
- Serve over HTTPS, and set the security headers the platform supports — content
  security policy, strict transport security, and frame protection at minimum.

**Data at rest**

- Hash passwords with a current password-hashing algorithm — bcrypt or Argon2, never a
  general-purpose hash.

**Dependencies and review**

- Beyond the core's dependency-review rule: keep dependencies patched rather than pinned
  and forgotten.
- Run the security linters and static analysis the project supports, and read what they
  report.
- Review every change for its security implications, not only its correctness.

**When something is exposed**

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
