# Agentic Development Starter Kit

This repository helps tech-aware non-developers guide AI coding agents through a safe,
repeatable software-development lifecycle. It supplies the working rules, questions,
documents, and readiness checks an agent needs to move from an idea toward a well-tested
codebase without assuming a programming language or application stack.

## Current repository status: NOT READY

This repository's onboarding documents, dependency contract, and conformance scenario
definitions are available for review, but V1 is not complete and must not yet be relied
on as a fully configured starter kit. The following work is still missing:

- user approval of the canonical policy, any approved personal-policy synchronization,
  and recorded conformance evidence; and
- Claude Code and Codex smoke evaluations.

You may review these documents and their safety model now. Do not treat documentation
review as evidence that complete bootstrap, dependency, conformance, or smoke testing has
run. See [current continuing context](docs/CONTINUING.md) for the verified state and
remaining work.

## What you get

- A portable [agent policy](AGENTS.md) covering collaboration, engineering, Git,
  security, approvals, and evidence-based completion.
- A [bootstrap workflow](BOOTSTRAP.md) an agent can follow in a repository you choose.
- A [dependency contract](docs/DEPENDENCIES.md) that resolves the latest official Flux
  and Superpowers versions at installation time and covers agent-owned installation,
  verification, and recovery.
- A runtime-neutral [conformance specification and evidence ledger](tests/CONFORMANCE.md).
- Plain-language guides to the [development lifecycle](docs/SDLC.md),
  [Git](docs/GIT.md), [security](docs/SECURITY.md), and
  [deployment readiness](docs/DEPLOYMENT-READINESS.md).
- Reusable templates for a [project overview](templates/docs/project-overview.md),
  [continuing context](templates/docs/CONTINUING.md),
  [decision records](templates/docs/DECISIONS.md), and an
  [operations runbook](templates/docs/RUNBOOK.md).
- A [glossary](docs/GLOSSARY.md) and a guide to
  [optional extensions](docs/EXTENSIONS.md).

The intended outcome is a repository with clear goals, approved design decisions,
durable context, safe working practices, and verifiable evidence. The kit does not
promise that an application is deployable merely because its documents exist.

## What you need

The only core technical prerequisites are:

1. A repository or project directory you want to prepare.
2. Git, so changes can be reviewed and recovered safely.
3. An AI coding agent that can read and write files and use Git directly.

No Python, Node.js, application runtime, cloud provider, or technology stack is required
by the kit itself. If Git is unavailable, the bootstrap workflow stops and explains how
to obtain it instead of continuing without version control. After one confirmation, the
agent installs missing Flux and Superpowers and verifies that the active agent harness
can discover them.

## Adopt the kit

1. Give your agent access to this repository and identify the target repository.
2. Ask it to follow [BOOTSTRAP.md](BOOTSTRAP.md) against that target.
3. If Flux or Superpowers is missing, review one confirmation that explains the official
   sources and user-level changes. The agent performs the installation and verification;
   you do not run dependency commands.
4. Review the agent's inspection report and answer its plain-language discovery
   questions about users, goals, constraints, success, and risk.
5. Review and explicitly approve the proposed design before implementation begins.
6. Continue through the lifecycle in [docs/SDLC.md](docs/SDLC.md), keeping decisions,
   verification, and restart context in the target repository.

Bootstrap preserves existing `AGENTS.md` and `CLAUDE.md` files. An agent may propose a
manual merge for your review, but it must not overwrite or automatically merge existing
instructions.

## Limits and approval boundaries

After approval, bootstrap may automatically install only its two workflow dependencies:
Flux and Superpowers. This is separate from project dependencies, application plugins,
and runtime tooling. It installs them only when absent; any modified, differently
sourced, unidentified, ambiguous, conflicting, invalid, or not-discoverable installation
is preserved for manual follow-up. A verified official, intact, enabled, discoverable
installation is valid as-is without an upstream version comparison.
V1 does not select or install a project stack, generate an application, deploy software,
install optional capabilities from [optional extensions](docs/EXTENSIONS.md), or manage
workflow dependency upgrades. Unavailable tools must be reported honestly and never
described as active.

Expect the agent to pause for explicit approval before deployment or publication,
destructive actions, purchases, credential handling, external messages, commits and
other consequential Git operations, or material security and privacy decisions. Design
approval is required before behavior-changing implementation. A readiness result is not
deployment permission.

For the full document map, see the [documentation index](docs/README.md).
