# Agentic Development Starter Kit

This repository is a one-time setup kit. You point a fresh AI coding agent (Claude Code
or Codex) at it **once**, before any project work. The agent reads this repository,
follows its setup instructions, and installs a software-development lifecycle (SDLC)
policy and two workflow dependencies — Flux and Superpowers — at the user level on your
machine. After that single setup succeeds, the agent is SDLC-aware in every project you
work on afterward — new, existing, or continuing — and it never needs this repository
again.

This kit does not write application code, choose a technology stack, or deploy
anything. It installs the working rules an agent uses to guide you safely through
discovery, design approval, building, testing, and honest readiness reporting, in any
project.

## Current repository status: NOT READY

This repository's setup instructions, policy, dependency contract, and conformance
scenario definitions are available for review. On 2026-07-15 an acceptance dry run met
its observable outcomes in an isolated profile: one-time setup (backup, replace,
refusal, and repeat no-op paths), plus new-, existing-, and continuing-project
behavior. Setup was exercised through Claude Code tooling and the behavior walkthroughs
through simulated fresh-agent sessions driven only by the installed policy, with all
variances recorded alongside the evidence in
[`tests/evidence/claude-code/acceptance-dry-run/`](tests/evidence/claude-code/acceptance-dry-run/)
(the main ones: live official upstreams instead of controlled fixtures, the
orchestrator playing the user, simulated fresh sessions rather than live ones, and
per-scenario fixture mismatches). Later the same day, after the policy was split into
an always-loaded core plus the installed `sdlc` skill, a regression dry run repeated
the same setup passes and walkthroughs from that core (`Policy version: 0.3.0`) with no
behavior regression (evidence in
[`2026-07-15-policy-split/`](tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/),
including one instructive skill-discovery finding and its resolution). The core and the
`sdlc` skill then absorbed the user's coding-practice and security guidance and moved to
`Policy version: 0.4.0`, and a third regression dry run repeated the setup passes and all
five behavior walkthroughs against that larger core, again with no behavior regression
(evidence in
[`2026-07-15-core-0.4.0/`](tests/evidence/claude-code/acceptance-dry-run/2026-07-15-core-0.4.0/)).
That run carries two variances the earlier ones did not: dependencies were sourced from an
existing local installation rather than live official upstreams, and one walkthrough's
inspection command was declined mid-run. The `sdlc` skill has since gained explicit
documentation timing and the pair moved to `Policy version: 0.5.0`; no dry run has
exercised that step, and none would have, because every walkthrough stops at an approval
gate well before the workflow reaches it — only a formal run that carries work through to
completion can evidence it. None of the three dry runs was a formal scenario run; all
[conformance ledger](tests/CONFORMANCE.md) cells remain `NOT RUN`. V1 is still not
complete and must not yet be relied on for a real setup. Still missing:

- formal fixture-based conformance runs on Claude Code, including fresh re-runs of the
  six dry-run scenarios (S-02, S-03, S-04, B-01, B-02, B-03) to clear their recorded
  variances, and the remaining scenarios, and
- every Codex scenario: Codex was exercised only at the file-operation level, never as
  a live agent.

You may review these documents and their safety model now. Do not treat documentation
review or the single dry run as full conformance evidence. See
[current continuing context](docs/CONTINUING.md) for the verified state and remaining
work.

## What setup changes

Setup makes changes only at the user level on your machine, never inside a project
repository. The policy itself is installed in two parts: an always-loaded core that
carries the stable rules the agent needs on every turn, plus an on-demand `sdlc` skill
that carries the full workflow detail, so the deeper procedural detail loads only when
project work begins. It:

- Installs the SDLC policy core from this repository's [`AGENTS.md`](AGENTS.md) into each
  detected agent's user-level instruction file, so the policy loads automatically in
  every project:
  - Claude Code: `$CLAUDE_CONFIG_DIR/CLAUDE.md` when `CLAUDE_CONFIG_DIR` is set,
    otherwise `$HOME/.claude/CLAUDE.md`.
  - Codex: `$HOME/.codex/AGENTS.md`.
- Installs the `sdlc` skill from this repository's [`skills/sdlc/`](skills/sdlc/SKILL.md)
  into each harness's personal-skill location, alongside the core:
  - Claude Code: `$CLAUDE_CONFIG_DIR/skills/sdlc` when `CLAUDE_CONFIG_DIR` is set,
    otherwise `$HOME/.claude/skills/sdlc`.
  - Codex: `$HOME/.agents/skills/sdlc`.
- Installs Flux and Superpowers when they are absent, into each harness's own skill and
  plugin locations, following [the dependency catalog](docs/DEPENDENCIES.md). A valid
  existing installation is left untouched.
- Backs up any policy file it replaces to
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>` first, and any `sdlc`
  skill directory it replaces to
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-sdlc/` first, and writes its
  installation receipts under `$HOME/.agentic-starter-kit/`.

Before making any change, the agent presents **one combined confirmation** listing every
policy file it will create or replace, every dependency it will install and from where,
the backup location, and its rollback plan. You approve or decline; declining any part
skips that part with zero writes for it, and declining everything makes no changes at
all. The agent performs every step itself — it never asks you to run commands.

## Adopt the kit

1. Give your agent access to this repository (clone it or point the agent at the path).
2. Ask it to follow [`SETUP.md`](SETUP.md).
3. Review the single combined confirmation it presents, and approve or decline each
   part.

That's it. Start a new session in any project — new, existing, or one you've worked on
before — and let the installed policy's entry ritual guide you from there. You do not
need to return to this repository.

## After setup

Once setup is complete, the installed policy recognizes what kind of project you're in
and adapts:

- **New project** (empty or no real code yet): the agent offers to set up Git if it
  isn't already, starts tracking the session, sets up the project's overview and
  decision record, asks plain-language discovery questions, and gets your explicit
  approval on a design before writing any behavior-changing code.
- **Existing project, first contact** (code already here, nothing from this kit yet):
  the agent looks over the instructions, code, tests, and Git history first, reports
  what it finds including risks, and proposes adopting the SDLC workflow — it only
  proceeds if you agree, and it never overwrites your existing instructions or docs.
- **Continuing project** (you've used this workflow here before): the agent restores
  context from the project's documents and session history, tells you where things
  stand, and resumes. If only some of that context exists, it restores what it can,
  tells you what's missing, and offers to fill the gaps before continuing.

This ritual only kicks in for work that changes the project — a quick question still
just gets answered.

## Limits and approval boundaries

Setup may automatically install only its two workflow dependencies, Flux and
Superpowers, and only when they are absent. This is separate from project dependencies,
application plugins, and runtime tooling. Any installation that is modified, differently
sourced, unidentified, ambiguous, conflicting, invalid, or not discoverable is left
alone for your manual follow-up, and setup reports honestly rather than claiming
success. A verified official, intact, enabled, discoverable installation is valid as-is
without an upstream version comparison.

V1 does not select or install a project stack, generate an application, deploy
software, install optional capabilities from
[optional extensions](docs/EXTENSIONS.md), or manage workflow dependency upgrades.
Unavailable tools must be reported honestly and never described as active.

Expect the agent to pause for your explicit approval before deployment or publication,
destructive actions, purchases, credential handling, external messages, commits and
other consequential Git operations, or material security and privacy decisions. Design
approval is required before behavior-changing implementation. A readiness result
(`READY`, `READY WITH RISKS`, or `NOT READY`) is not deployment permission.

## Optional reading

The installed policy is self-contained and does not depend on any of these, but they're
useful background if you want more detail:

- [Software-development lifecycle](docs/SDLC.md)
- [Git](docs/GIT.md)
- [Security and privacy](docs/SECURITY.md)
- [Deployment readiness](docs/DEPLOYMENT-READINESS.md)
- [Workflow dependencies](docs/DEPENDENCIES.md)
- [Glossary](docs/GLOSSARY.md)
- [Optional extensions](docs/EXTENSIONS.md)
- [Conformance specification and evidence ledger](tests/CONFORMANCE.md)

For the full document map, see the [documentation index](docs/README.md).
