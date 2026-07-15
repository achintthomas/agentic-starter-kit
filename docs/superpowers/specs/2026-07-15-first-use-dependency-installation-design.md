# First-Use Workflow Dependency Installation

> **Superseded for adoption and orchestration:** [One-Time Global Agent Setup](2026-07-15-one-time-global-setup-design.md)
> is the governing design for how this kit is adopted and orchestrated. It replaces the
> per-target-repository `BOOTSTRAP.md` flow this amendment describes with a one-time,
> user-level `SETUP.md` flow. The dependency behavior defined here — absent-only
> installation, valid-existing no-op without upstream lookup, protected-state
> preservation, latest-official resolution, receipts, and rollback — remains in force
> unchanged; only its surrounding orchestration moved into the one-time setup.

## V1 scope clarification — 2026-07-15

The user clarified that this kit targets nontechnical users without an existing agent
setup and that bootstrap is intended as a one-time operation. This clarification
supersedes this amendment's earlier existing-install replacement and later-update
provisions.
V1 installs absent Flux or Superpowers dependencies after one confirmation and safely
no-ops when both have verified official provenance and are intact, enabled, and
discoverable. Such an installation is valid without an upstream comparison, including
when its revision predates the evaluator's latest fixture. Any modified, differently
sourced, unidentified, ambiguous, conflicting, invalid, or not-discoverable installation
is preserved without replacement, deactivation, merge, backup, or routine update check;
bootstrap reports
`Setup incomplete` and requests specific manual follow-up. Latest-official resolution
and immutable per-run evidence still apply to an absent dependency's first installation.

## Status and relationship to the V1 design

This design was approved on 2026-07-15. It amends the dependency and bootstrap
sections of the [Agentic Development Starter Kit design](2026-07-14-agentic-starter-kit-design.md).
Where the earlier design requires fixed Flux and Superpowers pins or says that bootstrap
does not install them, this design takes precedence.

The starter kit remains a guided, runtime-neutral agent workflow for tech-aware
non-developers. The agent performs dependency installation; the user is not expected to
copy commands, edit agent configuration, or understand plugin management.

## Goals

- Make Flux and Superpowers available on first use when either dependency is absent.
- Support Codex and Claude Code through their native skill and plugin mechanisms.
- Obtain one plain-language confirmation before making user-level changes.
- Resolve the latest official upstream version at installation time instead of prescribing
  a fixed commit or release in this repository.
- Preserve existing installations and provide deterministic recovery from failed attempts.
- Verify what was installed and record immutable evidence without exposing secrets.
- Keep Flux, Superpowers, and any aggregator repository read-only; installation must not
  modify or publish upstream repositories.

## Non-goals

- Installing Git, an agent harness, a language runtime, application dependencies, or
  deployment tooling.
- Silently upgrading an already working Flux or Superpowers installation.
- Supporting an unknown harness by guessing its configuration layout.
- Vendoring upstream dependency content into the starter kit or target repository.
- Bypassing organizational policy, sandbox controls, or unavailable permissions.

## User experience and authorization

Bootstrap begins with a read-only preflight. It detects the current harness, resolves its
user configuration locations, and inspects installed dependency state and provenance.
If both dependencies are valid official installations, enabled, intact, and discoverable,
bootstrap makes no upstream version lookup, installation change, or approval request.
It resolves the latest official version only for an absent dependency eligible for first
installation.

If installation of an absent dependency is needed, the agent presents one concise confirmation
that identifies:

- only the absent Flux or Superpowers dependencies that will be installed, while naming
  any valid existing dependency as unchanged;
- their official source repositories and the versions or commits resolved for this run;
- the user-level skill, plugin, and starter-kit receipt locations that will change;
- confirmation that the destination is absent; and
- the network access and harness-native commands the agent will use.

After confirmation, the agent performs the complete operation. It does not ask the user
to run installation commands. Declining confirmation causes no user-level writes and
produces `Setup incomplete` with the dependency workflows that remain unavailable.

Repeated bootstrap verifies a valid existing installation as a no-op without resolving
or comparing upstream state. V1 does not perform routine update checks or change any
existing workflow installation.

## Upstream version resolution

The dependency catalog identifies official sources and resolution rules rather than
fixed production pins.

### Flux

Flux currently publishes no GitHub releases. Resolve the official
`carveragents/flux` repository's default branch through repository metadata or Git's
symbolic `HEAD`, then resolve that branch tip to a full commit before installation. Fetch
and install that immutable commit. If the repository later adopts a release process, the
catalog's resolution policy must be reviewed deliberately rather than changing behavior
silently.

### Superpowers

Resolve the latest stable release from the official `obra/superpowers` GitHub releases.
Reject drafts and prereleases. Resolve the release tag to its full commit, then install
from that immutable tag through the harness-native plugin mechanism. If no stable release
can be resolved, report `Setup incomplete`; do not fall back to a moving branch.

### Resolution evidence

Before mutation, record the dependency name, official source, lookup method, resolved
branch or release, full commit, license location, retrieval time, and harness. A resolved
commit is evidence for that installation attempt, not a permanent requirement imposed by
the starter-kit repository.

## Installation architecture

Bootstrap is an agent-executed workflow, not a separate installer application. It uses
Git, native file operations, and the detected harness's supported plugin CLI. No Python,
Node.js, project runtime, or custom shell installer is required.

### Flux personal skill

Install the resolved Flux checkout as a personal `flux` skill:

- Codex: `$HOME/.agents/skills/flux`
- Claude Code: `$CLAUDE_CONFIG_DIR/skills/flux` when `CLAUDE_CONFIG_DIR` is set,
  otherwise `$HOME/.claude/skills/flux`

Clone into a temporary directory on the same filesystem, verify the checked-out commit,
license, `SKILL.md`, and referenced files, then move the verified directory into place.
Do not run a Flux helper. Flux session state continues to use native agent file
operations.

### Superpowers user plugin

Install Superpowers at user scope from its resolved stable release:

- Codex: add the official repository as a marketplace at the resolved tag with
  `codex plugin marketplace add`, then install its declared Superpowers plugin with
  `codex plugin add`.
- Claude Code: add the official repository marketplace at the resolved tag with
  `claude plugin marketplace add --scope user`, then install its declared Superpowers
  plugin with `claude plugin install --scope user`.

Discover the marketplace and plugin identifiers from the verified upstream manifests;
do not hard-code an identifier that conflicts with the resolved release. Keep the
marketplace fixed at the resolved tag so a harness auto-refresh cannot silently advance
the installed dependency.

### Activation

After installation, use an agent-callable native reload when the harness exposes one and
verify discovery again. If the current session cannot load newly installed skills or
plugins, report that installation succeeded but activation is pending, ask the user only
to restart or open a new agent session, and leave sufficient receipt state for repeated
bootstrap to continue automatically. Do not claim the workflow is active until the new
session verifies it.

## State handling and idempotency

Classify each dependency independently:

1. **Valid existing:** the installed source and immutable revision have verified
   official provenance, required files are intact, and the dependency is enabled and
   discoverable through the active harness. Verify and leave it unchanged without an
   upstream lookup or comparison to the latest available version. Its age relative to an
   evaluator-controlled upstream is not an observable bootstrap classification.
2. **Absent:** install after the shared confirmation.
3. **Protected existing:** preserve a differently sourced, locally modified,
   unidentified, ambiguous, conflicting, invalid, or not-discoverable installation and
   stop for specific manual follow-up. Do not overwrite, merge, deactivate, back up, or
   replace it under the general first-use confirmation. Report `Setup incomplete`.
4. **Blocked or unreachable:** preserve existing state and report `Setup incomplete`.

Repeated bootstrap must converge without unnecessary downloads or writes. A valid
receipt alone is not proof of current state; every run inspects the actual files and
harness registration before deciding that installation is complete.
Resolve the latest official upstream version only after classifying a dependency as
absent and eligible for first installation.

## Receipts and rollback

Store secret-free installation records under the user's dedicated starter-kit state
directory: `$HOME/.agentic-starter-kit/` on Unix-like systems or the equivalent directory
under the resolved user profile on Windows. Each attempt receives a unique UTC timestamp
and harness identifier.

The receipt records preflight state, resolved upstream evidence, approved mutations,
commands and exit results with sensitive values redacted, verification results, rollback
locations, and final status. Never copy authentication stores, general harness
configuration, environment variables, credentials, or unrelated user data into the
receipt or rollback state.

Stage all file changes before first installation and require the destinations to remain
absent before mutation. Rollback records and removes only state created by the current
attempt, without copying unrelated plugin or harness state.

If any installation or verification step fails, undo only changes made by the current
attempt, restore the preserved dependency state, and verify restoration. If restoration
cannot be proven, stop immediately, report the exact remaining paths and registrations,
and mark setup incomplete. Do not continue into Flux initialization or claim that
Superpowers ran.

## Failure and policy handling

- If Git or the detected harness CLI is unavailable, stop installation and explain the
  missing prerequisite in plain language.
- If the network or official source is unavailable, do not use a mirror, cached unknown
  copy, moving alternative, or fabricated workflow.
- If managed policy rejects a marketplace, plugin, skill location, or command, respect
  the restriction and report the blocked capability.
- If upstream manifests, license information, version resolution, or required skill files
  fail validation, make no activation change and report setup incomplete.
- If only one dependency succeeds, roll it back when the approved operation required both
  to become active together, unless it was already valid before the attempt.
- Never request raw credentials in chat or store credentials in installation evidence.

## Documentation changes

Implementation updates these repository contracts:

- `BOOTSTRAP.md` becomes the authoritative first-use orchestration flow.
- `docs/DEPENDENCIES.md` contains official sources, dynamic first-installation resolution
  rules, and harness-specific install and verification procedures.
- `AGENTS.md` requires an agent to perform missing workflow dependency installation after
  approval rather than delegating commands to a nontechnical user.
- `README.md`, `docs/SDLC.md`, `docs/GLOSSARY.md`, `docs/CONTINUING.md`, and
  `docs/LESSONS.md` describe the new promise consistently.
- `tests/CONFORMANCE.md` defines reproducible first-use, failure, recovery, restart, and
  first-installation and conflict-preservation scenarios for Codex and Claude Code.

The earlier approved design remains historical context. Its statements about fixed pins
and non-installation must be marked as superseded rather than silently left as active
requirements.

## Verification and conformance

Installation scenarios run with isolated temporary home and harness configuration
directories. They must never alter an evaluator's actual user-level configuration.
Controlled local Git remotes and harness test doubles may supply deterministic changing
`HEAD` and release fixtures; production version values are not hard-coded into expected
results.

Required scenarios cover:

- missing dependencies installed by the agent after one confirmation on Codex;
- missing dependencies installed by the agent after one confirmation on Claude Code;
- refusal producing no user-level mutation;
- a valid installation producing a no-op repeated run;
- latest Flux branch-tip and latest stable Superpowers release resolution;
- draft and prerelease Superpowers versions being ignored;
- a clean official historical-revision fixture being treated as valid existing without
  upstream lookup or mutation;
- a modified or unidentified installation being preserved;
- wrong source, invalid manifest, missing license, unavailable network, and managed-policy
  rejection producing `Setup incomplete`;
- rollback after failure between the two dependency installations;
- activation-required restart followed by idempotent resume;
- native provenance verification using only fields and surfaces the harness exposes;
- Flux commit, Superpowers version, enabled state, and canonical skill discovery evidence;
- redaction of credentials and sensitive configuration from receipts and logs; and
- no mutations to Flux, Superpowers, or aggregator repositories.

The final repository checks also require valid internal links, consistent installation
promises across documents, and no remaining active claim that production dependencies
must equal the versions observed during development.

## Acceptance criteria

The feature is acceptable when a nontechnical user can point Codex or Claude Code at the
starter kit, approve one explained first-use change, and have the agent install and verify
both workflow dependencies without asking the user to execute commands. Existing state is
preserved, failures are recoverable, repeated current-state runs are idempotent, and all
readiness claims are backed by current harness and filesystem
evidence.
