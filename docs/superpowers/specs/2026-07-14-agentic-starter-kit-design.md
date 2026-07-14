# Agentic Development Starter Kit

## Summary

Build a runtime-neutral, guided SDLC system for tech-aware non-developers who want agents to produce near-deployment-ready codebases.

The Flux work changes the original approach in two ways:

- Do not add Python detection, fallbacks, helper installation, or helper tests. Flux assumes no language runtime and uses native agent file operations.
- Use published Flux commit `2b90b56` as the clean baseline. After adding the shared `AGENTS.md` initialization template, publish a new Flux commit and pin that final SHA in the starter kit.

V1 is a reference repository users point an agent toward, not an application template or runtime-specific installer.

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
- Skill discipline: use applicable skills such as Superpowers and Flux when available; do not imitate a missing skill while claiming it ran.
- Engineering quality: simplicity, readable boundaries, minimal changes, error handling, maintainability, testing, documentation, and dependency hygiene.
- Git safety: preserve user changes, use focused commits, avoid destructive operations, and require authorization for commits, pushes, merges, branch deletion, and worktree cleanup.
- Security: secrets management, server-side validation, authorization, least privilege, safe logging, dependency review, and stack-relevant protections.
- Risk gates: require explicit approval for deployment, purchases, destructive actions, credentials, external messages, and material security decisions.
- Completion discipline: never claim success without fresh verification evidence.
- Continuity: keep durable project facts in documentation and transient progress in Flux sessions.
- Capability-aware behavior: use subagents and model right-sizing only when the active runtime supports them and the task benefits.
- Stable policy: instruction files are not session memory and change only when project policy intentionally changes.

Consolidate duplicated advice, correct current typos, and remove overly language-specific rules unless expressed as conditional conventions.

### 3. Synchronize the personal master instructions

- Back up `~/.claude/CLAUDE.md`.
- Replace its body with the approved runtime-neutral policy.
- Keep `~/.codex/AGENTS.md` as its existing symlink so Claude Code and Codex continue sharing one master.
- Verify both paths resolve to identical content.
- Do not add personal paths, project-specific agents, or runtime-only commands to the portable policy.

### 4. Extend Flux initialization

Starting from Flux `2b90b56`:

- Add a versioned snapshot of the canonical `AGENTS.md` baseline.
- Update repository initialization so native agent file operations:
  - create the baseline only when the target lacks `AGENTS.md`;
  - never overwrite or automatically merge populated instructions;
  - preserve malformed or active Flux state and report it;
  - continue creating only missing documentation;
  - remain independent of Python, Node, shell scripts, and project runtimes.
- Keep runtime-specific adapters out of Flux; it creates only the universal baseline.
- Add provenance identifying the starter-kit policy version or commit from which the snapshot came.
- Add native acceptance scenarios for empty repositories, existing instructions, repeated initialization, active sessions, and malformed pointers.
- Commit and push Flux, then commit and push only its updated submodule pointer in `carver-tools`, preserving unrelated submodule changes.
- Record the final published Flux SHA in the starter kit dependency catalog.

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
6. Initialize Flux using native file operations.
7. Confirm or guide installation or access to pinned Flux and Superpowers versions.
8. Establish project purpose, users, constraints, acceptance criteria, and risk level in plain language.
9. Produce the initial design and obtain approval before implementation.
10. Leave the target ready for the normal Superpowers and Flux lifecycle.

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

The canonical policy version for V1 is `0.1.0`. The root policy, synchronized personal
master, and Flux snapshot must identify that version in provenance without duplicating
project-specific content.

### 6. Define readiness and dependency contracts

Use a stack-neutral readiness result with three outcomes:

- `READY`: required checks pass and no material risk remains.
- `READY WITH RISKS`: checks pass but disclosed, accepted risks remain.
- `NOT READY`: required checks, evidence, configuration, or approvals are missing.

The agent may prepare deployment configuration but may not deploy without explicit approval.

Maintain a dependency catalog containing:

- Flux repository, final pinned commit, MIT attribution, capabilities, and verification instructions.
- Superpowers repository `https://github.com/obra/superpowers`, pinned release `6.1.1`,
  MIT attribution, supported workflows, and official installation references.
- Update policy: review upstream release notes and rerun conformance scenarios before changing a pin.
- Honest degraded behavior when dependencies are unavailable; never claim the full kit is active.

## Test Plan

### Repository and policy checks

- Root Markdown links and referenced files resolve.
- `AGENTS.md`, the global master, and the Flux snapshot match except for documented provenance.
- `CLAUDE.md` remains a thin adapter with no duplicated policy.
- No secrets, personal paths, runtime-specific assumptions, or unlicensed copied content enter the kit.
- The repository contains no required Python, Node, or project-runtime command.
- The final Flux pin and Superpowers `6.1.1` resolve to published upstream versions.

### Bootstrap scenarios

- Empty target repository receives missing baseline instructions, documentation, and valid Flux state.
- Existing `AGENTS.md` remains unchanged and produces a merge recommendation.
- Existing `CLAUDE.md` remains unchanged.
- Repeated bootstrap is idempotent.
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
- V1 does not generate application code, choose a technology stack, deploy software, or install runtime-specific plugins automatically.
- V1 references pinned upstream Flux and Superpowers releases instead of vendoring them.
- Tandem and domain-specific skills remain optional extensions.
- Existing repository instructions are never overwritten automatically.
- The starter-kit repository is the canonical source for the portable policy; global instructions and the Flux snapshot are synchronized copies with provenance.
