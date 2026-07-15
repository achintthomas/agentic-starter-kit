# Bootstrap a Target Repository

These instructions are for an AI coding agent preparing a repository chosen by the user.
They require only native file operations and Git. Do not run application generators,
choose a stack, install runtime-specific plugins, write application code, or deploy.

## 1. Resolve the target and capabilities

Ask the user for the target repository if it is not unambiguous. State the resolved
target before changing it, and do not treat this starter-kit repository as the target
unless the user explicitly says so.

Confirm that you can read and write files in the target and invoke Git. If native file
access is missing, stop and explain which capability is unavailable. If Git is missing,
stop safely and explain in plain language that Git records changes and enables recovery.
Direct the user to the official Git installation instructions for their operating system
or their managed-device administrator. Do not initialize files or substitute another
version-control method until Git is available.

Determine whether the target is already inside a Git repository. If it is only a project
directory with no Git metadata, report that fact. Do not run `git init` or ask for
authorization yet; first complete the instruction and documentation inspection in step 2.

## 2. Inspect before changing anything

Read the target's applicable instructions and durable documentation. Inspect its code,
configuration, tests, dependency records, and Git state. Look for exposed credentials or
personal data without printing their values. Report:

- what the project appears to do and what is still unclear;
- existing changes, branches, and repository state that must be preserved;
- existing `AGENTS.md`, `CLAUDE.md`, Flux state, project documents, and conventions;
- test and verification facilities already present;
- possible secrets exposure, security-sensitive areas, and other material risks; and
- missing capabilities or dependencies that will limit setup.

If a credential appears exposed, do not repeat or move it. Limit further exposure and
recommend revocation or rotation through an approved protected channel before continuing
with affected work.

After completing this inspection, return to any reported absence of Git metadata. Explain
that `git init` creates local version-control metadata but does not publish anything.
Obtain explicit confirmation, then run `git init` only if approved. If the user declines,
stop and report `Setup incomplete`; do not change project files without the repository
protection required by this kit.

## 3. Resolve and install workflow dependencies

Before any Flux initialization, read the starter kit's authoritative
[dependency catalog](docs/DEPENDENCIES.md) and follow its current resolution,
installation, verification, receipt, and rollback contract. Keep Flux, Superpowers, and
any aggregator repository read-only; do not modify or publish to them.

Perform these steps in order:

1. Detect whether the active harness is Codex or Claude Code and resolve the real user
   profile, harness configuration, personal skill, plugin, marketplace, receipt, rollback,
   and staging paths. Do not infer paths from examples or guess how an unsupported
   harness is configured.
2. Without changing user state, inspect the live Flux files and Superpowers registration,
   installed provenance, enabled state, and workflow discovery. If a dependency is absent,
   resolve its latest official version according to the dependency catalog. Do not query
   upstream merely to compare or update an existing valid installation. Validate the
   applicable official sources, licenses, manifests, required files, and paths as the
   dependency catalog requires.
3. Classify each installed dependency from the current filesystem and harness evidence.
   A receipt, resolved commit, or completed download is per-run evidence, not a repository
   pin or proof that the active harness can discover the workflow.
4. Make no write, request no confirmation, upstream lookup, or download when
   both dependencies have verified official installed provenance, are intact and enabled,
   and every required workflow is discoverable in the active harness.
5. Preserve and stop on any locally modified, differently sourced, unidentified,
   ambiguous, conflicting, invalid, or not-discoverable installation. Request specific
   manual follow-up and report `Setup incomplete`; do
   not overwrite, merge, deactivate, or replace that state under the general first-use
   confirmation.
6. Only absent dependencies enter the general confirmation flow. Explain
   the official sources, resolved versions and full commits,
   destinations, network access, harness-native commands, staging,
   and rollback plan. Then ask for one plain-language confirmation covering the proposed
   first-use installation. A refusal causes no user-level write and must
   be reported as `Setup incomplete` with the unavailable workflows named.
7. After approval, the agent performs all staging, installation, verification,
   activation, receipt, and rollback operations in the dependency catalog. Do
   not broaden that approval to unrelated user or harness state.
   **Do not ask the user to run installation commands.**
8. After any installation or verification failure, roll back every change made by the
   current attempt.
   This applies to a single dependency installation. If the confirmed
   operation is joint, also roll back a newly successful companion dependency that was
   not current before the attempt. Verify restored files and native registration. If
   restoration cannot be proven, stop and report the remaining paths and registrations.
9. Use a native, agent-callable reload when available and repeat discovery. If the current
   session cannot load a verified installation, report `Setup incomplete` because
   activation is pending and ask the user only to restart or open a new agent session.
   Resume the checks in that session and do not claim the workflows are active until
   discovery succeeds.

Repeated bootstrap verifies an official, intact, enabled, discoverable installation as
a safe no-op without comparing it with upstream. V1 does not perform routine update
checks or replace any existing workflow installation.

The dependency catalog's complete failure rules govern. Report `Setup incomplete` for,
without limiting those rules: declined confirmation; missing Git, harness CLI, capability,
or permission; unavailable network or an unreachable official source; an unresolved
latest stable release, tag, or commit; an invalid or unverified license, manifest,
required file, or path; managed-policy or sandbox rejection; a partial installation; any
installation or verification failure not fully restored; rollback uncertainty; modified
or otherwise invalid or not-discoverable state awaiting manual follow-up; or pending
activation. Continue only safe
work that does not depend on the unavailable workflow, and never imitate a missing
dependency while saying it ran.
Never request raw credentials in chat, place them in files, or store them in receipts,
logs, or rollback state.

## 4. Preserve the existing instruction system

Identify every applicable instruction file, not only `AGENTS.md` and `CLAUDE.md`. If any
instruction file exists, explain its scope and precedence, compare it with the kit policy,
and describe conflicts or gaps. Require a reviewed merge or an explicit user choice
before adding the canonical `AGENTS.md`. This includes a target that has `CLAUDE.md` but
no `AGENTS.md`: do not silently add a competing policy. Never overwrite or automatically
merge existing instructions.

When the user has reviewed the instruction system and chosen the kit policy, copy the
kit's root `AGENTS.md` only if the agreed target path is absent. Add a thin Claude adapter
only when `CLAUDE.md` is absent and the adapter will point to the agreed canonical target
instructions. Record any intentional precedence or unresolved conflict.

Treat every run as potentially repeated. Create only missing documents, preserve
populated documents, and report what already exists. Do not erase or replace unfamiliar
state to make setup look clean.

## 5. Map the target documents

Respect an inspected target's established documentation conventions. Otherwise use this
default source-to-destination map:

- `templates/docs/project-overview.md` → `docs/project-overview.md`
- `templates/docs/CONTINUING.md` → `docs/CONTINUING.md`
- `templates/docs/DECISIONS.md` → `docs/DECISIONS.md`
- `templates/docs/RUNBOOK.md` → `docs/RUNBOOK.md`

The project overview, continuing context, and decision log are required for complete
bootstrap because discovery, handoff, and the approved initial design need durable homes.
Preserve a populated destination and integrate content only through review. The runbook
may be deferred only when the project has no current operational or deployment surface;
record the reason, owner, and trigger for creating it in continuing context. If a required
artifact is missing or an alternate destination is used, record its status and mapping.
An unresolved required artifact means `Setup incomplete`.

## 6. Establish Flux continuity safely

Use native file reads and writes to inspect `.flux/`. Do not require a language runtime
or helper script. Enter this step only after step 3's
current dependency installation and activation checks pass.

- If no Flux state exists and the verified installed Flux skill is available,
  initialize the required directories, active-session pointer, and session document
  exactly as that skill specifies.
- If a valid inactive state exists, preserve it and start or resume a session according
  to the user's goal.
- If an active session exists, do not replace it. Report it and ask whether to resume it
  or close it through the documented Flux workflow.
- If state or an active pointer is malformed, preserve it, describe the problem without
  inventing values, and pause Flux initialization until it can be reviewed.

Record transient progress and evidence in the active Flux session only when valid Flux
instructions are available. Keep durable project facts in project documentation and
stable agent policy in instruction files.

## 7. Discover the project in plain language

Ask only the questions needed to complete the target's project overview:

- What are you trying to make or improve?
- Who will use it, and what problem should it solve for them?
- What is included now, and what is deliberately excluded?
- What constraints matter: time, cost, compatibility, privacy, accessibility, or policy?
- What observable results would make this work acceptable?
- What could cause meaningful harm, loss, or difficult recovery?

Use [the project overview template](templates/docs/project-overview.md) as a model, but
resolve links relative to the target and do not overwrite an existing overview. Confirm
your summary with the user rather than treating silence as approval.

## 8. Produce and approve the initial design

Inspect enough current behavior to propose a design proportionate to the goal. Explain
the approach, boundaries, alternatives, important tradeoffs, verification strategy, and
risks in plain language. Record material decisions using the
[decision template](templates/docs/DECISIONS.md).

Obtain explicit user approval of the design before behavior-changing implementation.
Then leave a small, verifiable implementation plan that uses tests first, review, and
fresh evidence. Do not begin implementation as part of bootstrap unless the user has
separately authorized it after approving the design.

## 9. Hand off honestly

Before reporting setup status, inspect the final Git state and all files touched. Record
current state, locked decisions, next steps, verification, and risks using the
[continuing template](templates/docs/CONTINUING.md). Report one of:

- **Setup complete:** the target is a Git repository; its instruction system was reviewed;
  all required target documents and any recorded runbook deferral are in place; valid
  continuity state is in place; Flux and Superpowers are both active and discoverable;
  and discovery and design approval are complete.
- **Setup incomplete:** identify every missing capability, dependency, approval, or
  malformed state and the safest next step.

Do not claim full setup when any required part is unavailable. Do not commit, push,
merge, deploy, publish, or clean up branches or worktrees without the specific approval
required by the target's instructions and the root [agent policy](AGENTS.md).
