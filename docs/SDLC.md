# The Software-Development Lifecycle

An SDLC is a repeatable way to turn a need into a reliable change. The stages below are
checkpoints, not bureaucracy: each catches a different kind of expensive mistake.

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
