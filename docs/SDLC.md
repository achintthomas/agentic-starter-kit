# The Software-Development Lifecycle

An SDLC is a repeatable way to turn a need into a reliable change. The stages below are
checkpoints, not bureaucracy: each catches a different kind of expensive mistake.

## 0. Activate the workflow

The workflow dependency preflight in `SETUP.md` runs once, at the user level, before any
project work. If Flux or Superpowers is missing, the agent explains the official sources
and proposed user-level changes, then asks for one confirmation. The agent installs only
the missing dependency or dependencies and verifies both dependencies.
The user does not need to run installation commands.

Setup installs only absent workflow dependencies. A verified official, intact,
enabled, discoverable installation is valid without an upstream comparison. Setup
preserves modified, differently sourced, unidentified, ambiguous, conflicting, invalid,
or not-discoverable installations for specific manual follow-up.
Installation
files or a receipt are not enough to call the workflow active: the current agent harness
must discover the installed skill and plugin first. If activation requires a restart,
report setup as incomplete until discovery succeeds in a new session. Once setup succeeds,
this activation step never needs to run again; the [project entry ritual](../AGENTS.md)
takes over for each project from there, using the
[per-classification procedures](../skills/sdlc/SKILL.md) it points to.

## 1. Discovery: understand the need

Identify the goal, users, current behavior, constraints, success criteria, and risks.
Inspect the repository before proposing changes. Write the agreed facts in a project
overview and keep unanswered questions visible.

## 2. Approve a design

Describe what will change, what will not, how parts interact, alternatives considered,
and important tradeoffs. The user must explicitly approve the design before work that
changes behavior begins. Record lasting choices in a decision log.

## 3. Write a plan

Break the approved design into small steps with a verification method for each. A
written plan should make partial progress reviewable and name any approval or dependency
needed.

When Superpowers is available, use `brainstorming` for design, `writing-plans` for the
approved implementation plan, `test-driven-development` for implementation,
`systematic-debugging` for failures, `verification-before-completion` before success
claims, `receiving-code-review` before acting on review feedback, and
`finishing-a-development-branch` at completion. On platforms with subagents,
execute plans with independent tasks through `subagent-driven-development`: use a fresh
implementer for each task and one independent task reviewer that returns specification
then quality verdicts. Fix blocking findings and repeat that review before the next task;
after all tasks, use `requesting-code-review` for a separate broad final review. If a plan
cannot be decomposed into independent tasks, escalate the plan instead of bypassing the
workflow. When subagents are unavailable, report that limitation and use the installed
skill's documented separate-session `executing-plans` workflow.

Assess model suitability for every task and review role. When selection is available,
use the least-powerful adequate model: fast and economical for bounded mechanical work,
standard for integration and judgment, and most capable for architecture, sensitive
security decisions, and broad final review. Scale task-review models to the diff's size,
complexity, and risk. Record the selection and rationale, or record when the platform
does not expose a choice.

## 4. Develop with tests first

For each behavior, write a focused test and confirm it fails for the expected reason.
Implement the smallest change that makes it pass, rerun relevant tests, then improve the
code while tests remain green. This is test-driven development, or TDD.

When behavior is unexpected, use systematic debugging: reproduce it, collect evidence,
locate the cause, test a specific explanation, and only then implement a fix. Guessing at
several fixes at once makes both diagnosis and review harder.

## 5. Review

Review the change against the approved design and for correctness, scope, security,
privacy, accessibility where relevant, maintainability, and preserved user work. Code
review may be performed by a person or a capable independent agent, but delegated
results still need verification.

## 6. Verify with fresh evidence

Run the relevant tests, static checks, builds, security checks, and targeted manual
checks supported by the project. Read their current output and inspect the final diff.
Report failures honestly; never infer that one passing check proves another.

Continuous integration (CI) runs agreed checks automatically when changes are proposed
or combined. CI improves consistency, but it does not replace local targeted evidence,
review, or deployment approval.

## 7. Preserve continuity

Keep stable policy in instruction files, durable facts and decisions in project docs,
and transient progress in Flux when Flux is available. Before stopping, update continuing
context with current state, next steps, evidence, and risks so another agent can resume
without guessing.

Use [Git guidance](GIT.md) throughout, apply the [security guide](SECURITY.md), and assess
[deployment readiness](DEPLOYMENT-READINESS.md) only after fresh verification.
