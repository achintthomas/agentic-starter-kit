# agentic-ai-starter-kit

## Overview

- Started: 2026-07-14T12:22:25-04:00
- Worktree: repository root (local path omitted for publication)
- Branch: unavailable
- Baseline HEAD: unavailable

## Goal

Design and build a runtime-neutral starter kit that helps AI coding agents guide
tech-aware non-developers through disciplined, near-deployment-ready software development.

## Progress

### Update - 2026-07-14T13:11:08-04:00

**Summary:** Refined the audience to tech-aware non-developers who need agents to teach
and enforce SDLC practices. Approved a runtime-neutral guided starter-kit design, removed
Flux's Python dependency, and prepared the durable design and restart documentation.

**Upstream work:**

- Flux `2b90b56` uses native agent file operations for session state.
- `carver-tools` `47d46d9` points to that Flux release.

**Pending:** Implement the canonical agent policy, onboarding workflow, SDLC guidance,
readiness contract, dependency catalog, and conformance scenarios described in the design.

## Final Summary

- Ended: 2026-07-14T13:11:08-04:00
- Duration: approximately 49 minutes
- Branch: `main` (renamed from the unborn `master` branch)
- Baseline HEAD: unavailable because the repository had no initial commit
- Commits before final handoff: 0; this summary forms part of the initial handoff commit
- Changed project files: four documentation files and this Flux session
- Completed: audience definition, product boundaries, architecture decisions, full plan,
  Flux runtime removal, upstream Flux publication, aggregator update, and restart handoff
- Incomplete: all starter-kit product implementation described in the approved design
- Key decision: V1 is a reference repository with a canonical `AGENTS.md`, not an
  application template or runtime-specific installer
- Problem and mitigation: Flux initially required Python; it was rewritten and reviewed
  to use native agent file operations with an explicit single-writer contract
- Dependencies: Flux remains an upstream dependency; Superpowers release `6.1.1` from
  `obra/superpowers` is the approved V1 pin; no application or language-runtime dependency
  was added
- Configuration: no deployment or runtime configuration was introduced
- Verification: upstream Flux and aggregator SHAs were verified after push; handoff
  documentation verification is performed before the initial repository commit
- Follow-up: read `docs/CONTINUING.md` and the approved design, then start a new Flux
  session from the initial handoff commit
