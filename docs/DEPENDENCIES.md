# Workflow Dependency Installation Contract

Checked: 2026-07-15

This catalog defines how an agent installs and verifies the starter kit's workflow
dependencies as part of the one-time setup in [`SETUP.md`](../SETUP.md). It governs only
the third-party dependencies Flux and Superpowers. The `sdlc` skill is **not** a
dependency: it is kit content copied from this checkout during `SETUP.md`'s policy step
alongside the always-loaded core, so this catalog does not resolve, version, or receipt
it — no upstream lookup applies and its provenance is the recorded kit commit. At every first
installation of a dependency, resolve the **latest official**
upstream state using the rules below. The full immutable revision resolved during a run
is evidence for that run and receipt, not a permanent product pin in this repository.
Flux, Superpowers, and any aggregator repository remain read-only: never modify or
publish to an upstream or aggregator.

The installation architecture is Git plus native agent file operations plus the
detected harness CLI. Commands below are ordered Git or harness operations: the agent
first resolves and validates every value, substitutes the real value, and then invokes
the command. Native agent inspection performs output comparisons, format checks, and
path checks. The contract does not require `sh`, PowerShell, Python, Node.js, or another
parser or installer helper.

## Shared first-use contract

Begin with a read-only preflight. Detect the harness, resolve its user-profile and
configuration paths, and inspect actual files, native registration, recorded provenance,
enabled state, and discovery without changing user state. If both dependencies are valid
official installations, enabled, and verified, make no write, upstream version lookup,
or confirmation request. Resolve the latest official version only for a dependency that
is absent and eligible for first installation.

Classify each dependency independently. Preserve any modified, differently sourced,
unidentified, ambiguous, conflicting, invalid, or not-discoverable installation and stop
for specific manual follow-up before
entering the combined setup confirmation. Report `Setup incomplete`. Do not treat the
combined setup confirmation as authority to overwrite, merge, deactivate, or replace an
existing installation.

When all work that remains is limited to absent dependencies, contribute the dependency
portion of the single combined setup confirmation described in
[`SETUP.md`](../SETUP.md#2-one-combined-confirmation), which also covers any policy-file
changes: name the official sources and resolved revisions, every user-level skill,
plugin, marketplace, receipt, and staging path that may change, required network access,
and the harness-native commands the agent will run. Obtain that one combined
confirmation, then have the agent perform the commands; never ask the user to copy them.
Declining the dependency portion causes no user-level write for dependencies and results
in `Setup incomplete`.

Store only secret-free receipts and current-attempt rollback state below the resolved user
profile's `.agentic-starter-kit` directory — the same parent directory setup uses for
policy-file backups under its `backups/` subdirectory (see
[`SETUP.md`](../SETUP.md#2-one-combined-confirmation)). Never copy authentication data,
general harness configuration, environment variables, credentials, or unrelated user
data.

## Flux

- **Official source:** [carveragents/flux](https://github.com/carveragents/flux)
- **License:** MIT; verify `LICENSE` in the resolved checkout.
- **Resolution:** Flux currently has no releases. Resolve its symbolic `HEAD` and
  **default branch**, then resolve that branch tip to a full commit. If upstream adopts a
  release model, require a reviewed design change rather than silently changing policy.
- **Capability:** Flux provides context and session continuity using native agent file
  operations. Do not install or invoke Python, Node.js, project runtimes, or Flux helpers.

### Resolve, stage, and verify Flux

Perform these operations in order:

1. Run `git ls-remote --symref https://github.com/carveragents/flux.git HEAD`.
   Through native agent inspection, require exactly one symbolic `HEAD` target under
   `refs/heads/` and define that result as `FLUX_DEFAULT_REF`.
2. Run `git ls-remote https://github.com/carveragents/flux.git
   <FLUX_DEFAULT_REF>`, substituting the resolved ref. Through native agent inspection,
   require exactly one full 40-hex-character branch-tip commit and define it as
   `RESOLVED_FLUX_COMMIT`.
3. Resolve the final skill location and a new attempt-specific staging directory on the
   same filesystem. Define the staging directory as `FLUX_STAGING_PATH`; require it not
   to exist. These variables are runtime evidence, not literal command assignments.
4. Substitute the validated values into these Git commands and run them in order:

   ```text
   git init "<FLUX_STAGING_PATH>"
   git -C "<FLUX_STAGING_PATH>" remote add origin https://github.com/carveragents/flux.git
   git -C "<FLUX_STAGING_PATH>" fetch --depth 1 origin "<RESOLVED_FLUX_COMMIT>"
   git -C "<FLUX_STAGING_PATH>" checkout --detach "<RESOLVED_FLUX_COMMIT>"
   git -C "<FLUX_STAGING_PATH>" rev-parse HEAD
   git -C "<FLUX_STAGING_PATH>" status --porcelain
   ```

5. Through native agent inspection, require `rev-parse HEAD` to equal
   `RESOLVED_FLUX_COMMIT`, require the status output to be empty, and require regular
   files `LICENSE`, `SKILL.md`, and `agents/openai.yaml` within `FLUX_STAGING_PATH`.
6. Immediately before installation, repeat steps 1 and 2. Require the symbolic `HEAD`,
   default ref, and branch-tip commit to agree exactly with `FLUX_DEFAULT_REF` and
   `RESOLVED_FLUX_COMMIT`; otherwise discard staging and restart preflight.

Inspect `LICENSE`, `SKILL.md`, and `agents/openai.yaml`; validate every local file they
reference exists inside the checkout and does not escape through a path or symlink. Only
then move the staged directory atomically into the resolved personal skill location:

- Codex: `.agents/skills/flux` under the resolved user profile. This is
  `$HOME/.agents/skills/flux` on Unix-like systems; `%USERPROFILE%\.agents\skills\flux`
  is the explanatory Windows equivalent.
- Claude Code: `skills/flux` under the resolved `CLAUDE_CONFIG_DIR` when it is set.
  Otherwise use `.claude/skills/flux` under the resolved user profile, such as
  `$HOME/.claude/skills/flux` on Unix-like systems or
  `%USERPROFILE%\.claude\skills\flux` on Windows.

Require the final skill path to remain absent immediately before installation. Any
existing path is a conflict: preserve it and report `Setup incomplete`. A current
verified checkout is a clean no-op: do not download, stage, back up, or replace it.

## Superpowers

- **Official releases:** [obra/superpowers/releases](https://github.com/obra/superpowers/releases)
- **License:** MIT; verify `LICENSE` at the resolved release commit.
- **Resolution:** Resolve the **latest stable** release whose metadata is neither draft
  nor prerelease, then resolve its tag to a full commit. There is no `main` fallback; if
  a stable release, tag, or commit cannot be verified, report `Setup incomplete`.
- **Capability:** Superpowers supplies design, planning, isolated execution,
  subagent-driven development, test-driven development, systematic debugging,
  independent review, verification, and branch-completion workflows.

### Resolve and install Superpowers

Use official release metadata to derive `SUPERPOWERS_TAG`; explicitly reject draft and
prerelease entries. Resolve the tag with Git, require a 40-character commit, and record
it as `RESOLVED_SUPERPOWERS_COMMIT`. These values are validated runtime evidence, not
literal assignments. Keep the marketplace at the resolved tag/ref so native refresh
cannot silently advance it.

Inspect the release checkout at that commit before mutation. For Codex, verify both
`.agents/plugins/marketplace.json` and `.codex-plugin/plugin.json`. For Claude Code,
verify both `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`. Validate
the expected marketplace and plugin names, version, official source, plugin skill path,
and `LICENSE`. Derive `SUPERPOWERS_MARKETPLACE_ID` and `SUPERPOWERS_PLUGIN_ID` from the
verified fields. Validate every required canonical skill.
Validate all manifest-declared local paths and assets. Require each target to exist
within the checkout and reject every symlink or path escape before mutation. Do not
hard-code an identifier that conflicts with the resolved release.

For Codex, first verify that the installed CLI supports the required marketplace,
plugin, `--ref`, and JSON operations. Then run:

```text
codex plugin marketplace add obra/superpowers --ref "$SUPERPOWERS_TAG" --json
codex plugin add "$SUPERPOWERS_PLUGIN_ID@$SUPERPOWERS_MARKETPLACE_ID" --json
```

Use the supported plugin-list JSON command to verify only the fields it actually exposes,
including the installed plugin identifier, version, and enabled state. Read the native
Codex marketplace configuration with sensitive values redacted to verify the official
`obra/superpowers` source and resolved `SUPERPOWERS_TAG`. Locate that marketplace's
native checkout, require a clean Git state, verify its `origin` source, and require
`git rev-parse HEAD` to equal `RESOLVED_SUPERPOWERS_COMMIT`. Verify canonical skills by
active-harness discovery. Do not infer marketplace ref, source, or commit from fields
that the plugin-list JSON does not expose.

For Claude Code, first verify that the installed CLI supports user-scoped marketplace
and plugin operations and JSON listing. Then run:

```text
claude plugin marketplace add "https://github.com/obra/superpowers.git#$SUPERPOWERS_TAG" --scope user
claude plugin install "$SUPERPOWERS_PLUGIN_ID@$SUPERPOWERS_MARKETPLACE_ID" --scope user
```

Use native list output for the fields it actually exposes. Verify official source,
resolved marketplace tag/ref, full commit, and skill discovery through the native
configuration, marketplace checkout, Git, and active-harness discovery evidence that
the installed Claude Code version supports. Do not invent list-output fields.

For either harness, this catalog requires discovery of every canonical workflow in the
following list: `using-superpowers`, `brainstorming`, `writing-plans`,
`using-git-worktrees`, `subagent-driven-development`, `executing-plans`,
`test-driven-development`, `systematic-debugging`, `receiving-code-review`,
`requesting-code-review`, `verification-before-completion`, and
`finishing-a-development-branch`.

## State classification

Classify each dependency independently from live filesystem and harness evidence:

1. **Valid existing:** installed official source and immutable provenance are verified,
   required files are intact, and the dependency is enabled and discoverable. Leave it
   unchanged without checking whether upstream has advanced. A historical revision that
   satisfies these local checks is valid; setup does not classify it by upstream age.
2. **Absent:** install after the combined setup confirmation.
3. **Protected existing:** preserve a modified, differently sourced, unidentified,
   ambiguous, conflicting, invalid, or not-discoverable installation and stop for
   specific manual follow-up. Do not overwrite, merge, deactivate, or replace it under
   the combined setup confirmation. Report `Setup incomplete`.
4. **Blocked:** preserve existing state and report `Setup incomplete`.

A receipt is not proof of state. Inspect current files and registration on every run.

## Receipt and rollback

Use a unique UTC timestamp plus harness identifier for each attempt under the resolved
user profile's `.agentic-starter-kit` directory, such as
`$HOME/.agentic-starter-kit/` on Unix-like systems or
`%USERPROFILE%\.agentic-starter-kit\` on Windows. Setup uses that same directory's
`backups/` subdirectory for policy-file backups; receipts and rollback state are
unaffected by that addition. Record preflight classification,
official source, lookup method, resolved branch or release and full commit, license
location, retrieval time, harness, approved paths and mutations, redacted command/exit
evidence, verification results, rollback locations and results, and
final status.

Stage changes before installation. For Flux, require the staging path, final skill path,
and attempt-specific rollback quarantine to be on the same filesystem; otherwise do not
mutate. Require the final path to be absent, move the verified staged directory atomically
into place, and record its fingerprint. If this installation or a later step in the same
attempt fails, atomically move only the current-attempt Flux directory into quarantine
and verify the final path is absent. Keep the quarantine and receipt until verification
passes, then remove only that quarantined directory. If a move or verification cannot be
completed, preserve the remaining paths, stop, and mark `Setup incomplete`.

On a current-attempt failure, use the matching native interface to remove only the newly
installed plugin and marketplace, substituting the verified identifiers:

```text
codex plugin remove "<plugin-id>@<marketplace-id>" --json
codex plugin marketplace remove "<marketplace-id>" --json
claude plugin uninstall "<plugin-id>@<marketplace-id>" --scope user
claude plugin marketplace remove "<marketplace-id>" --scope user
```

Run only the two commands for the detected harness and only for registrations created by
the current attempt. Verify their absence through the same native, configuration, Git,
filesystem, and discovery surfaces used after installation. Never copy authentication
stores or general harness configuration. If removal cannot be proven, stop, report
remaining paths and registrations, and mark `Setup incomplete`. If a confirmed joint
installation fails after one new dependency succeeds, roll that new dependency back
  unless it was already valid before the attempt.

## Activation

After installation, use an agent-callable native reload when available and repeat
discovery. If the current session cannot load newly installed skills or plugins, record
installation success but `Setup incomplete` with activation pending, and ask only for a
new session or restart. Never claim active capability before the restarted session
verifies discovery.

## Availability and credential safety

If Git, the supported harness CLI, network, official source, stable release, manifest,
license, required file, permission, or organizational policy is unavailable or cannot
be verified, do not guess, use a mirror, use an unidentified cache, fall back to a moving
branch, or imitate the missing workflow. Preserve current state and report
`Setup incomplete` with the blocked capability and safe next step. Never request raw
credentials in chat, print them in command evidence, or store them in receipts, logs, or
rollback state. Do not bypass sandbox or managed-policy controls.

Setup is also incomplete for partial installation, failed or unverified rollback, or
pending activation. Continue only work that does not depend on the unavailable workflow.

## Conformance evidence

Use isolated temporary home and harness directories for tests; never mutate an
evaluator's real profile. For each scenario, record the starter-kit commit, dependency,
official source, lookup method, resolved branch or stable release, tag where applicable,
full commit, license location and result, retrieval time, harness and CLI version,
preflight classification, requested and approved mutations, redacted command and exit
results, final installed paths, plugin/marketplace identifiers, version and enabled
state, source and resolved marketplace tag/ref, required-file checks, canonical skill
discovery, current-attempt rollback evidence, activation state, final result, and proof that
no upstream or aggregator was modified.

Controlled local Git remotes and harness test doubles may provide changing `HEAD` and
release fixtures. Expected production versions must not be hard-coded. Conformance must
cover Codex and Claude Code installation, refusal without mutation, valid-existing no-op,
latest-resolution behavior, prerelease rejection, preservation of every existing
protected or conflicting installation, invalid or blocked sources, mid-operation
rollback, restart/resume, secret redaction, and upstream immutability.
