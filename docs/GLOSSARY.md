# Glossary

Flux and Superpowers are workflow dependencies required for complete setup. The
extensions guide covers capabilities that are genuinely optional.

- **Acceptance criteria:** observable conditions that define success for a change.
- **Agent:** an AI tool that can inspect a project and take authorized actions.
- **Authentication:** proving who or what is making a request.
- **Authorization:** deciding what an authenticated identity may do.
- **Branch:** an independent line of Git history.
- **Build:** the process that turns source files into a runnable or distributable result.
- **CI:** continuous integration; automated checks run when changes are proposed or joined.
- **Commit:** a recorded Git snapshot with an explanatory message.
- **Configuration:** settings that change behavior without changing core source code.
- **Dependency:** external code, service, tool, or data a project relies on.
- **Deploy:** place a version into an environment where it can be used.
- **Design:** an agreed description of the approach, boundaries, and tradeoffs.
- **Flux:** a workflow dependency required for complete setup; it manages transient
  progress and restart context. When it is absent, the one-time setup installs the latest
  version resolved from the official upstream source after confirmation. If it remains
  unavailable, report degraded, incomplete setup and do not claim Flux ran. A verified
  official, intact, enabled, discoverable installation is valid without an upstream
  comparison; preserve other existing Flux states for manual follow-up.
- **Git:** version-control software that records and compares project changes.
- **Installation receipt:** a secret-free user-level record of official sources,
  immutable resolved revisions, approved changes, verification, rollback, and
  activation. The installation receipt is evidence about an installation attempt, not
  live proof that a dependency is present, enabled, or discoverable now.
- **Latest stable release:** the most recently published release that is neither a draft
  nor a prerelease.
- **Least privilege:** granting only the access needed for a task.
- **Migration:** a controlled change to stored data or infrastructure.
- **Observability:** evidence from logs, metrics, traces, and health signals about behavior.
- **One-time setup:** the single agent-executed pass, via `SETUP.md`, that installs the
  user-level policy — the compact core plus the `sdlc` skill — and workflow dependencies;
  never repeated per project.
- **Project entry ritual:** the installed policy's classification of any repository as
  new, existing, or continuing, and the actions each requires.
- **Remote:** another Git repository used to exchange commits.
- **Repository:** a project and its Git-tracked history.
- **Rollback:** return to a previously working version or state.
- **Runbook:** reviewed instructions for operating and recovering a system.
- **SDLC:** the repeatable lifecycle from discovery through operation and learning.
- **Secret:** sensitive credential material such as a token, key, or password.
- **Stack:** the technologies used to build and run a project.
- **Superpowers:** a workflow dependency required for complete setup; it supports design,
  planning, subagent-driven implementation, TDD, debugging, independent review,
  verification, and branch completion. When it is absent, the one-time setup installs
  the latest stable release resolved from the official upstream source after
  confirmation. If it remains unavailable, report the missing workflow rather than
  imitating it. A verified official, intact, enabled, discoverable installation is valid
  without an upstream comparison; preserve other existing states for manual follow-up.
- **TDD:** test-driven development; confirm a test fails before implementing its behavior.
- **User-level policy:** the SDLC policy installed at the user level so it applies in
  every project. It is a core-plus-skill pair: a compact always-loaded core in the
  agent's user-level instruction file, and an `sdlc` skill in the agent's personal-skill
  location that carries the full workflow detail loaded on demand.
- **Verification:** fresh evidence that a stated requirement or check is satisfied.
- **Worktree:** an additional working directory linked to the same Git repository.
