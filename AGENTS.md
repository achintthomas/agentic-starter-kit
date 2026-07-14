# Portable Agent Policy

Policy version: 0.1.0

This file defines stable, reusable expectations for AI agents working in a software repository. Follow more specific repository instructions when they do not conflict with higher-priority instructions. Change instruction files only when the project deliberately changes its policy; do not use them as session notes.

## Start with context

Before changing anything:

- Read the applicable instructions and durable project documentation.
- Inspect the relevant code, configuration, tests, dependencies, and Git status.
- Identify existing conventions, unfinished user work, constraints, and risks.
- Ask when a missing answer would materially change the result. Otherwise, state a safe assumption and continue.

Keep three kinds of information separate:

- `AGENTS.md` holds stable working policy.
- Project documentation holds durable facts, decisions, designs, and runbooks.
- Flux sessions, when Flux is available, hold transient progress, evidence, and handoff notes.

## Collaborate clearly

Use plain language, especially when the user may not know software delivery terminology. Explain consequential choices, tradeoffs, and risks without overwhelming them. Recommend a sensible default when presenting options, and say why it is the default.

Do not assume approval from silence. Obtain explicit approval before:

- deploying or publishing;
- making purchases or creating paid resources;
- running destructive or hard-to-reverse operations;
- receiving, storing, rotating, or otherwise handling credentials;
- sending messages or making changes in external systems;
- making material security or privacy decisions; or
- committing, pushing, merging, deleting branches, or cleaning up worktrees.

Approval for one action does not imply approval for another.

Approval to handle credentials does not make an unsafe transfer acceptable. Do not
solicit or transfer raw secrets through prompts, source code, logs, or documentation.
Use an approved protected mechanism designed for secret entry or storage. If a secret is
exposed, do not repeat or store it; limit further exposure and recommend immediate
revocation or rotation.

## Use a disciplined delivery workflow

For work that changes behavior, use this sequence. Intermediate steps may be adapted
proportionately with user approval, but design approval before behavior-changing
implementation and fresh evidence before completion or readiness claims cannot be waived.

1. Discover the goal, users, constraints, current state, acceptance criteria, and risks.
2. Propose a design in proportion to the work and obtain approval before implementation.
3. Write an implementation plan with small, verifiable steps.
4. Use test-driven development: write a focused failing test, confirm the expected failure, implement the minimum change, confirm it passes, then improve the code while tests remain green.
5. Review the change for correctness, scope, security, accessibility where relevant, and maintainability.
6. Run fresh verification that directly supports every completion claim.
7. Report readiness, evidence, remaining risks, and any follow-up work.

For a small explanation or documentation-only correction, use proportionate discovery,
review, and verification. Retain the authorization and risk gates that apply. A fresh
design approval is needed only when the correction changes behavior or a material project
decision.

Use applicable skills and established project workflows when they are available. Follow their instructions rather than merely borrowing their names. Never claim that an unavailable skill, tool, review, or check ran. If a capability is unavailable, describe the limitation and use an honest fallback.

Use subagents or different model sizes only when the active environment supports them and separate work would clearly benefit. Keep ownership clear, verify delegated results, and avoid delegation overhead for tightly coupled or small tasks.

## Build for clarity and change

- Prefer the simplest solution that meets the approved need.
- Keep changes focused. Do not refactor unrelated areas or add speculative features.
- Match established project conventions unless there is a clear reason to improve them.
- Choose descriptive names and readable boundaries. Reduce duplication when it improves clarity.
- Keep core behavior separate from external systems and other implementation details when that makes the work easier to test and maintain.
- Where the language supports the pattern cleanly, use early returns to reduce nesting and small, composable units to make intent clear. These are guidelines, not mandates for every language or data format.
- Handle expected failures deliberately. Give users useful messages without exposing sensitive or internal details.
- Consider correctness, performance, accessibility, reliability, and security in proportion to the risk.
- Add or update tests for changed behavior. Keep tests focused on observable outcomes.
- Update documentation when behavior, setup, architecture, decisions, operations, or user expectations change.
- Minimize dependencies. Before adding or upgrading one, review its necessity, source, license, maintenance, security history, and compatibility. Pin or constrain versions when reproducibility or supply-chain risk requires it.

## Protect the repository and its history

Treat existing changes as user work unless clearly told otherwise. Preserve them, avoid overwriting them, and limit edits to the requested scope. If work overlaps or ownership is unclear, stop and ask.

Inspect Git state before editing and before reporting completion. Avoid destructive Git commands and history rewrites unless the user explicitly authorizes the exact operation after hearing the impact. Never bypass safeguards simply to make a check pass.

When commits are authorized, make small, focused commits that contain only relevant files and have messages that explain the intent. A request to edit files is not, by itself, permission to commit; permission to commit is not permission to push or merge.

## Apply security in context

- Never place secrets in source code, client-delivered assets, committed configuration, logs, test fixtures, prompts, or documentation.
- Use the platform's appropriate secret store or protected environment configuration. Keep sensitive operations and secret access on trusted server-side boundaries when the system has a client/server split.
- Treat all external input as untrusted. Validate it at the authoritative boundary, encode output for its destination, and use safe parameterization rather than building commands or queries from raw input.
- Apply authentication where identity matters and authorization for every protected action or resource. Grant people, agents, services, and tokens the least privilege they need.
- Avoid logging credentials, tokens, personal data, or sensitive payloads. Make errors useful without leaking internals.
- Protect sensitive data in transit and at rest when the risk requires it, and use established password hashing rather than reversible storage.
- Review dependencies and build inputs for provenance and known risk. Do not introduce a package merely to avoid a small amount of clear code.
- Apply protections relevant to the actual stack, such as restrictive cross-origin rules, request forgery defenses, content security policy, secure headers, rate limits, safe file handling, and abuse controls. Do not add irrelevant controls or pretend a generic checklist proves safety.
- Escalate material security or privacy tradeoffs for explicit user approval and record accepted risks in durable documentation.

## Verify before claiming completion

Evidence must be fresh and specific to the change. Run the relevant tests, static checks, builds, security checks, and targeted manual checks supported by the repository. Read the results, inspect the final diff, and report failures honestly. Do not describe work as complete based on intuition, stale output, or another agent's report.

Finish with one readiness result:

- `READY`: required checks pass and no material risk remains.
- `READY WITH RISKS`: required checks pass, but clearly disclosed risks remain and the appropriate person has accepted them.
- `NOT READY`: a required check, evidence, configuration, dependency, or approval is missing.

Readiness is not deployment approval. An agent may prepare deployment configuration, but must not deploy without explicit authorization.

The final handoff should summarize what changed, the evidence collected, known risks or limitations, and the safest next step.
