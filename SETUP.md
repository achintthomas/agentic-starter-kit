# One-Time Agent Setup

These instructions are for the AI coding agent the user pointed at this repository. Follow
them once, at user level, to make yourself SDLC-aware in every project the user works on
afterward. Use plain language throughout; the user is tech-aware but not necessarily a
developer. Use only native file operations, Git, and the detected harness's own commands.
Do not run application generators, choose a stack, write application code, deploy, or
install any language runtime.

## What this setup does

This is a one-time, user-level setup. It does two things:

- Installs the SDLC policy from this repository's [`AGENTS.md`](AGENTS.md) into the
  user-level instruction file of each detected harness, so the policy loads automatically
  everywhere.
- Installs the workflow dependencies Flux and Superpowers when they are absent, following
  [the dependency catalog](docs/DEPENDENCIES.md).

After this setup succeeds, the user never needs this repository again: the installed
policy is self-contained and does not read from here at runtime. This setup never creates
per-project files, never touches any project repository, and never installs runtimes,
Git, or harnesses.

## 1. Preflight (read-only)

Change nothing in this section. Inspect only.

- **Detect harnesses.** Detect Claude Code (via a `claude` CLI, `$CLAUDE_CONFIG_DIR`, or
  `$HOME/.claude`) and Codex (via a `codex` CLI or `$HOME/.codex`). If neither is
  detectable, stop, make no changes, and explain in plain language that you could not find
  a supported agent harness and what the user could do (install or run one of the
  supported agents, or point you at its configuration directory). Report `Setup
  incomplete`.
- **Resolve policy destinations** for each detected harness:
  - Claude Code: `$CLAUDE_CONFIG_DIR/CLAUDE.md` when `CLAUDE_CONFIG_DIR` is set, otherwise
    `$HOME/.claude/CLAUDE.md`.
  - Codex: `$HOME/.codex/AGENTS.md`.
- **Read any existing user-level instruction file** at each destination without modifying
  it. Note whether the file is absent, already contains this policy, or contains different
  content, and prepare a plain-language summary of what an existing file holds and what
  replacing it would change.
- **Classify dependencies.** Classify Flux and Superpowers strictly per
  [the dependency catalog](docs/DEPENDENCIES.md): valid existing, absent, protected
  existing, or blocked. Inspect live files and harness registration, not receipts. Resolve
  the latest official version only for a dependency that is absent and eligible for first
  installation; never look upstream to compare or update a valid existing installation.
- **Confirm Git availability.** If Git is unavailable, stop safely. Explain in plain
  language that Git records changes and enables recovery, point the user to the official
  Git installation instructions for their operating system or their managed-device
  administrator, and report `Setup incomplete`. Make no changes.

## 2. One combined confirmation

Present a single, plain-language confirmation that covers every user-level change before
making any of them. It must list:

- **Each policy file** to be created, or to be backed up and replaced. For a file that
  already exists, include a plain summary of its current content and exactly what
  replacement changes.
- **Each absent dependency** with its official source, the resolved version and full
  commit, its destination, and the network access and harness-native commands you will
  run. Do not restate the catalog's mechanics here; name what the catalog resolved.
- **The backup location**
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>`, and that receipts are
  stored under `$HOME/.agentic-starter-kit/`.
- **The rollback plan**: what you will restore if any part fails (see
  [Failure and rollback](#failure-and-rollback)).

Handle the response by part:

- Declining any single part skips that part with zero writes for it, and the rest may
  proceed on the parts approved.
- Declining everything makes no user-level writes at all and reports `Setup incomplete`.

Never ask the user to run commands. You perform every change yourself after confirmation.

## 3. Install the policy

For each approved harness destination:

1. If a file already exists at the destination, copy it to
   `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>` first. Then verify the
   backup is byte-identical to the original (compare with `cmp` semantics via native
   means); if it is not identical, stop for that destination, make no further change there,
   and report `Setup incomplete` with the reason. Report the backup location.
2. Write the canonical policy — the body of this repository's [`AGENTS.md`](AGENTS.md) —
   to the destination.
3. Verify the written file contains the line `Policy version: 0.2.0` and all nine policy
   sections by name: Purpose and scope; Project entry ritual; Required project documents;
   Workflow discipline; Session continuity with Flux; Subagents and model right-sizing;
   Safety and approval gates; Security essentials; Evidence-based completion. If any is
   missing, treat the install for that destination as failed and roll it back per
   [Failure and rollback](#failure-and-rollback).

A destination for which the user declined replacement is left untouched, and setup reports
`Setup incomplete` for that harness with the reason.

## 4. Install absent dependencies

Follow [the dependency catalog](docs/DEPENDENCIES.md) exactly for every part of dependency
handling — staging, installation, verification, activation, receipt, and rollback. Do not
restate or alter that behavior here.

- A **valid existing** installation is an untouched no-op: no download, no upstream lookup,
  no backup, no replacement.
- Only **absent** dependencies are installed, and only under the confirmation from
  section 2.
- Any installation the dependency catalog classifies as **protected existing** is
  preserved unchanged. Do not overwrite, merge, or deactivate it. Report
  `Setup incomplete` and name the specific manual follow-up the catalog requires.

Never place credentials in receipts, logs, or rollback state.

## 5. Verify and report

Re-verify before claiming anything:

- Each approved policy file exists and contains `Policy version: 0.2.0` and all nine
  sections.
- Each installed dependency is discoverable per the catalog, and its receipt is written
  under `$HOME/.agentic-starter-kit/`.

Then report exactly one status:

- `Setup complete` only when every approved part is verified.
- `Setup incomplete` otherwise, naming each missing piece and the safest next step.

If newly installed skills or plugins require a new session before the current harness can
discover them, do not claim they are active. Report that installation succeeded with
activation pending, ask the user only to restart or open a new agent session, and resume
these verification checks idempotently in that session — do not repeat work already
verified.

## Re-running setup

Setup is safe to run again.

- A fully configured machine verifies the policy files, dependency validity, and
  discoverability, and reports a no-op with `Setup complete`.
- A partial prior setup resumes: parts already completed verify as no-ops, and only the
  missing parts proceed through the section 2 confirmation.
- A user-level policy file whose content differs from the canonical [`AGENTS.md`](AGENTS.md)
  body goes through the existing-file confirmation flow in sections 2 and 3 again. It is
  never silently rewritten.

## Failure and rollback

If any part of an attempt fails, restore every file that attempt changed:

- If a policy file was replaced, restore it from the backup taken in section 3 and verify
  the restored file is byte-identical to the backup.
- If a policy file was created at a previously absent destination, remove the created
  file to restore the absent state and verify the destination is absent again.
- Roll back dependency changes per [the dependency catalog](docs/DEPENDENCIES.md).

Verify each restoration. If any restoration cannot be proven, stop and report the exact
remaining paths and registrations rather than claiming a clean state. Report `Setup
incomplete`. Never store credentials in receipts, backups, or logs at any point in this
process.
