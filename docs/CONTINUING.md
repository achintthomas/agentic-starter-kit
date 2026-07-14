# Continuing the Agentic Starter Kit

Start here when resuming this project. The approved product design is in [Agentic Development Starter Kit](superpowers/specs/2026-07-14-agentic-starter-kit-design.md).

## Current state

This repository is at its first durable handoff. Product implementation has not started;
the handoff material defines the intended product, decisions, and execution order.

The product is a runtime-neutral SDLC starter kit for tech-aware non-developers who use AI coding agents. It is not an application template and must not assume what users want to build.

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
3. Start a new Flux session using native file operations. Record the baseline commit, goal, and the fact that this handoff is the approved design.
4. Inspect the current shared master instructions at `~/.claude/CLAUDE.md` and its
   `~/.codex/AGENTS.md` symlink. Use the approved design as the complete source for the
   reusable policy; do not search for or expose private project-specific instruction files.
5. Draft the root `AGENTS.md` first. Consolidate the existing development and security principles with the workflow, Git safety, risk gates, continuity, and verification rules in the approved design.
6. Review the policy for plain language, duplication, runtime assumptions, personal paths,
   project-specific rules, and contradictions. Apply the locked decisions in the approved
   design; ask the user only if a newly discovered conflict would require changing them.
7. Add the thin `CLAUDE.md` adapter, human-facing `README.md`, and agent-facing `BOOTSTRAP.md`.
8. Add the exact guides, templates, dependency catalog, and conformance file layout named
   in the approved design. Pin Superpowers to `https://github.com/obra/superpowers`
   release `6.1.1`.
9. After the canonical policy is approved, back up and synchronize the personal master instructions. Verify the Codex symlink resolves to identical content.
10. Starting from Flux `2b90b56`, add the versioned policy snapshot and native initialization scenarios. Publish Flux, then update only its aggregator submodule pointer. Record the resulting Flux SHA in this repository’s dependency catalog.
11. Run the full verification checklist below. Update the Flux session and durable docs after each meaningful milestone.

## Verification and release criteria

Before calling V1 complete:

- All internal Markdown links resolve and the onboarding path is understandable without prior SDLC knowledge.
- The canonical `AGENTS.md`, personal master, and Flux snapshot match except for documented provenance.
- `CLAUDE.md` remains a thin adapter with no copied policy.
- No required workflow invokes Python, Node, or another language runtime.
- No secrets, personal paths, stale project-specific rules, or unlicensed copied content are present in the distributed policy, adapters, or bootstrap guidance.
- Flux and Superpowers references resolve to published, pinned upstream versions with licenses and verification instructions.
- Bootstrap scenarios pass for an empty repository, existing instruction files, repeated initialization, missing Git, unavailable upstream dependencies, and active or malformed Flux state.
- Behavior scenarios demonstrate discovery before code, design approval, TDD, systematic debugging, preservation of user changes, safe credential handling, approval gates, session recovery, and evidence-based completion.
- Claude Code and Codex smoke evaluations pass while the distributed policy remains runtime-neutral.
- The final worktree is reviewed, documentation reflects actual behavior, and any remaining risk is explicitly recorded.

Do not deploy, tag, or publish a release merely because the documents exist. The implementation and conformance evidence must be complete.
