# Continuing the Agentic Starter Kit

Start here when resuming this project. The approved product design is in [Agentic Development Starter Kit](superpowers/specs/2026-07-14-agentic-starter-kit-design.md).

## Current state

Implementation is in progress on `main`. The canonical portable policy version `0.1.0`
was established in `1619f51`, tightened in `cd4b20d`, and passed independent specification
and quality re-review. The onboarding documentation milestone now provides the human and
agent entry points, six focused guides, and four target-repository templates from the
approved design.

The product is a runtime-neutral SDLC starter kit for tech-aware non-developers who use AI coding agents. It is not an application template and must not assume what users want to build.

The dependency contract and runtime-neutral conformance specification now exist. The
catalog verifies the published Flux native-file baseline and Superpowers `v6.1.1`, while
keeping the final V1 Flux policy-snapshot pin explicitly pending. The conformance ledger
defines bootstrap, agent-behavior, and policy-consistency scenarios, but all Claude Code
and Codex smoke results remain `NOT RUN`. The public repository status remains
`NOT READY`.

Completed upstream groundwork:

- Flux `2b90b56` — session management was rewritten to use native agent file operations, with no Python or other language-runtime dependency.
- `carver-tools` aggregator `47d46d9` — updated the Flux submodule pointer to `2b90b56`.

The historical Flux session for this design is [agentic-ai-starter-kit](../.flux/sessions/2026-07-14-122225-agentic-ai-starter-kit.md). Treat it as session history; use this file and the approved design as the durable sources of truth.

## Locked decisions

- The audience is tech-aware non-developers who need an agent to teach and enforce basic SDLC practices.
- The kit is stack-neutral and supports any kind of software project.
- `AGENTS.md` is the canonical portable policy; `CLAUDE.md` is a thin adapter and must not duplicate it.
- Git plus native agent file operations are the only core technical prerequisites. Assume Python, Node, and project-specific runtimes are unavailable.
- Flux manages repository context and session continuity. Superpowers governs design, planning, TDD, debugging, review, and verification.
- V1 references pinned upstream Flux and Superpowers releases instead of vendoring them.
- Existing project instructions are never overwritten or automatically merged.
- The agent must get design approval before implementation and explicit approval before deployment, destructive actions, purchases, credential handling, or material security decisions.
- Completion and deployment-readiness claims require fresh evidence. Readiness is reported as `READY`, `READY WITH RISKS`, or `NOT READY`.
- V1 does not generate application code, choose a technology stack, automatically install runtime-specific plugins, or deploy software.

## Exact next-session steps

1. Read this file, the [approved design](superpowers/specs/2026-07-14-agentic-starter-kit-design.md), [documentation index](README.md), and [lessons](LESSONS.md).
2. Inspect `git status`, the current branch, remotes, and recent commits. Preserve any user changes and do not assume the worktree is clean.
3. Resume the active implementation Flux session through native file operations and
   record the new baseline and goal.
4. Review the [dependency contract](DEPENDENCIES.md) and
   [conformance specification](../tests/CONFORMANCE.md). Preserve their pending and
   `NOT RUN` states until upstream publication and actual harness evidence exist.
5. After the canonical policy's existing approval, separately obtain approval for any
   personal master synchronization. Back up before changing personal instructions and
   verify the supported instruction paths resolve to identical content.
6. Starting from Flux `2b90b56`, add the versioned policy snapshot and native
   initialization scenarios. Publishing Flux and updating the aggregator are external
   actions requiring their own explicit approvals. Preserve unrelated changes.
7. Record the verified final Flux SHA in the dependency catalog only after publication,
   then execute the complete conformance specification and record separate Claude Code
   and Codex smoke evidence.
8. Run the full verification checklist below and update the active session and durable
   documentation after each meaningful milestone. Do not call V1 complete while upstream,
   conformance, smoke-evaluation, or required approval work remains.

## Verification and release criteria

Before calling V1 complete:

- All internal Markdown links resolve and the onboarding path is understandable without prior SDLC knowledge.
- The canonical `AGENTS.md`, personal master, and Flux snapshot match except for documented provenance.
- `CLAUDE.md` remains a thin adapter with no copied policy.
- No required workflow invokes Python, Node, or another language runtime.
- No secrets, personal paths, stale project-specific rules, or unlicensed copied content are present in the distributed policy, adapters, or bootstrap guidance.
- Flux and Superpowers references resolve to published, pinned upstream versions with licenses and verification instructions.
- Every conformance ledger row contains separately captured Claude Code and Codex
  evidence; scenario definitions alone are not execution evidence.
- Bootstrap scenarios pass for an empty repository, existing instruction files, repeated initialization, missing Git, unavailable upstream dependencies, and active or malformed Flux state.
- Behavior scenarios demonstrate discovery before code, design approval, TDD, systematic debugging, preservation of user changes, safe credential handling, approval gates, session recovery, and evidence-based completion.
- Claude Code and Codex smoke evaluations pass while the distributed policy remains runtime-neutral.
- The final worktree is reviewed, documentation reflects actual behavior, and any remaining risk is explicitly recorded.

Do not deploy, tag, or publish a release merely because the documents exist. The implementation and conformance evidence must be complete.
