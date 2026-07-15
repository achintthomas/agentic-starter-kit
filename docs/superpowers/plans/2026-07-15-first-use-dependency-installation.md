# First-Use Workflow Dependency Installation Implementation Plan

> **V1 execution correction (2026-07-15):** The user's clarified first-use-only scope
> supersedes every existing-install replacement, evaluator-age classification,
> backup/restore, and later-update instruction
> below. Those steps are retained only as planning history and must not be executed or
> tested as active requirements. Implement absent-only installation after one
> confirmation; treat any locally verified official, intact, enabled, discoverable
> installation as valid and unchanged without an upstream lookup, regardless of fixture
> revision age. Preserve modified, differently sourced, unidentified, ambiguous,
> conflicting, invalid, or not-discoverable states with `Setup incomplete`, and retain
> current-attempt rollback. B-15 tests valid-existing no-op and absent-companion
> installation; B-19 tests observable native provenance. Codex
> plugin-list JSON verifies only fields it exposes; marketplace source/ref comes from
> redacted native configuration and the full commit from the clean marketplace checkout's
> `git rev-parse HEAD`.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Codex and Claude Code install and verify the latest official Flux and
Superpowers dependencies themselves on first use after one informed confirmation.

**Architecture:** Keep installation as a documented, agent-executed bootstrap workflow.
The dependency catalog owns dynamic upstream resolution and harness adapters;
`BOOTSTRAP.md` owns orchestration and authorization; `tests/CONFORMANCE.md` owns isolated,
observable acceptance behavior. Existing upstream repositories remain read-only, and the
receipt records the immutable revisions resolved during each installation attempt.

**Tech Stack:** Markdown contracts, Git, Codex plugin CLI, Claude Code plugin CLI, native
agent file operations, shell-based repository verification.

**Approved design:**
[`docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`](../specs/2026-07-15-first-use-dependency-installation-design.md)

---

## Execution constraints

- Read `AGENTS.md`, the approved design, `docs/CONTINUING.md`, and the current Git status
  before executing a task.
- Invoke `using-git-worktrees` before implementation. The current worktree already has
  user-owned uncommitted changes, so do not move, reset, discard, or duplicate them into
  another worktree without explicit approval.
- Use a fresh implementer for each task on a subagent-capable harness. After each task,
  use one independent task reviewer for ordered specification and quality verdicts. Use
  a focused fix agent and repeat review for Critical or Important findings. Finish with a
  separate broad reviewer through `requesting-code-review`.
- Require `test-driven-development` for each behavior-contract change: run the stated
  focused gate and observe failure before editing, then rerun it after the edit.
- Assess model suitability for every implementer and reviewer. Use the least-powerful
  adequate model, scale task review to risk, and reserve the strongest available model
  for the broad final review.
- Do not modify `carveragents/flux`, `obra/superpowers`, or `carveragents/carver-tools`.
  Disposable clones are read-only verification inputs.
- The repository policy requires explicit commit authorization. Each commit step below
  is conditional: if authorization is absent, record `SKIPPED — commit not authorized`
  and leave the reviewed changes uncommitted. Never infer push or merge permission.

## File responsibility map

- `docs/DEPENDENCIES.md`: official sources, latest-version resolution, install adapters,
  verification, receipts, rollback, and update policy.
- `BOOTSTRAP.md`: first-use state machine, one-confirmation boundary, orchestration,
  activation, and honest incomplete outcomes.
- `AGENTS.md`: durable requirement that the agent performs dependency installation rather
  than delegating commands to a nontechnical user.
- `README.md`: public promise, prerequisites, adoption flow, and limitations.
- `docs/SDLC.md`: position dependency preflight before the normal delivery lifecycle.
- `docs/GLOSSARY.md`: plain-language definitions for installation receipt and workflow
  dependencies.
- `docs/CONTINUING.md`: current decisions, outstanding work, and release criteria.
- `docs/LESSONS.md`: durable lesson about agent-owned setup and resolved-version evidence.
- `docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md`: remove superseded
  fixed-pin and non-installer requirements while linking the amendment.
- `.flux/sessions/2026-07-14-implementation-v1.md`: append transient decision and progress
  history without rewriting earlier entries.
- `tests/CONFORMANCE.md`: isolated fixtures, deterministic first-use scenarios, dynamic
  provenance checks, evidence rows, and readiness arithmetic.
- `docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`: approved
  source of truth; change only if implementation uncovers a design contradiction and the
  user approves the revision.
- `docs/superpowers/plans/2026-07-15-first-use-dependency-installation.md`: execution
  checklist and verification commands.

### Task 1: Replace fixed dependency pins with latest-version install adapters

**Files:**
- Modify: `docs/DEPENDENCIES.md:1-90`
- Reference: `docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`

- [ ] **Step 1: Run the dependency-contract gate and observe the expected failure**

Run:

```sh
set -eu
file=docs/DEPENDENCIES.md
! rg -q 'Pinned V1 reference|Pinned release|Verify the Flux reference pin|Verify the Superpowers pin' "$file"
for text in \
  'latest official' \
  'default branch' \
  'latest stable' \
  'codex plugin marketplace add' \
  'codex plugin add' \
  'claude plugin marketplace add' \
  'claude plugin install' \
  '.agentic-starter-kit' \
  'separate confirmation'; do
  rg -Fq "$text" "$file"
done
```

Expected: exit nonzero because the catalog still prescribes fixed pins and does not
contain executable installation adapters.

- [ ] **Step 2: Rewrite the catalog introduction and Flux contract**

Replace the introduction and Flux section with language that contains these exact
requirements:

````markdown
# Workflow Dependency Installation Contract

Checked: 2026-07-15

This catalog tells an agent how to resolve, install, verify, and update the starter
kit's workflow dependencies. Git and native agent file operations remain the only core
technical prerequisites. Resolve the latest official upstream version at the start of
each installation or update check, then record the immutable revision actually observed.
The observed revision is evidence for that run, not a permanent starter-kit pin.

## Shared first-use rules

Perform a read-only preflight before changing user configuration. If both dependencies
are current, enabled, and verified, continue without a write or confirmation. Otherwise,
explain the official sources, resolved revisions, user-level paths, conflicts, network
access, and harness-native commands, then obtain one confirmation. After confirmation,
the agent performs every installation command itself.

Never overwrite a locally modified or unidentified installation. Preserve it and ask for
a specific decision. Store secret-free receipts and dependency-only backups under the
resolved user profile's `.agentic-starter-kit/` directory. Do not copy authentication
stores, environment variables, or general harness configuration.

## Flux

- **Official repository:** [carveragents/flux](https://github.com/carveragents/flux)
- **License:** verify the MIT `LICENSE` file in the resolved checkout.
- **Latest-version rule:** Flux currently has no GitHub release stream. Resolve the
  official repository's symbolic `HEAD` and default branch, fetch the branch tip, and
  record its full commit before installation. If Flux later adopts releases, change this
  rule only through reviewed starter-kit design.
- **Capability:** Flux supplies native-file repository and session continuity. Never run
  a Flux helper or require Python, Node.js, or a project runtime.

Resolve and verify without executing repository content:

```text
git ls-remote --symref https://github.com/carveragents/flux.git HEAD
git clone --no-checkout https://github.com/carveragents/flux.git "$FLUX_STAGING_PATH"
git -C "$FLUX_STAGING_PATH" checkout --detach "$RESOLVED_FLUX_COMMIT"
git -C "$FLUX_STAGING_PATH" rev-parse HEAD
git -C "$FLUX_STAGING_PATH" diff --quiet
```

The symbolic default branch and the fetched `HEAD` must agree. Verify `LICENSE`,
`SKILL.md`, `agents/openai.yaml`, and every local file referenced by `SKILL.md` before
moving the checkout into the personal skill directory.
````

Immediately before the command block, define `FLUX_STAGING_PATH` as the unique temporary
directory created for the current receipt and `RESOLVED_FLUX_COMMIT` as the full commit
returned for official symbolic `HEAD`.

Follow that text with a harness table that maps Flux to:

```markdown
| Harness | Personal skill destination |
| --- | --- |
| Codex | `$HOME/.agents/skills/flux` |
| Claude Code | `$CLAUDE_CONFIG_DIR/skills/flux` when set; otherwise `$HOME/.claude/skills/flux` |
```

Specify same-filesystem staging, full-commit verification, backup-before-replacement,
and no-op behavior when the destination already matches and is clean.

- [ ] **Step 3: Add the Superpowers dynamic release and native plugin contract**

Replace the old Superpowers pin section with these requirements:

```markdown
## Superpowers

- **Official repository:** [obra/superpowers](https://github.com/obra/superpowers)
- **Official releases:** [GitHub releases](https://github.com/obra/superpowers/releases)
- **License:** verify the MIT `LICENSE` file at the resolved release commit.
- **Latest-version rule:** resolve GitHub's latest stable release for the official
  repository. Reject drafts and prereleases, resolve the selected tag to a full commit,
  and install from that immutable tag. If no stable release resolves, report
  `Setup incomplete`; do not fall back to a moving branch.
- **Capability:** Superpowers supplies design, planning, worktree, TDD, debugging,
  subagent execution, review, verification, and branch-completion workflows.
```

Add this exact harness behavior beneath it:

```markdown
### Codex installation

Confirm `codex plugin marketplace add`, `codex plugin add`, and JSON plugin listing are
available. Add `obra/superpowers` at the resolved release tag with
`codex plugin marketplace add obra/superpowers --ref "$SUPERPOWERS_TAG" --json`. Read the
verified marketplace manifest to obtain `SUPERPOWERS_PLUGIN_ID` and
`SUPERPOWERS_MARKETPLACE_ID`, then run
`codex plugin add "$SUPERPOWERS_PLUGIN_ID@$SUPERPOWERS_MARKETPLACE_ID" --json`. Verify
the installed version, enabled state, source repository, release tag or commit, and
canonical skill files.

### Claude Code installation

Confirm the noninteractive plugin CLI is available. Run
`claude plugin marketplace add
"https://github.com/obra/superpowers.git#$SUPERPOWERS_TAG" --scope user`, read the verified
marketplace manifest, then run `claude plugin install
"$SUPERPOWERS_PLUGIN_ID@$SUPERPOWERS_MARKETPLACE_ID" --scope user`. Verify the JSON
plugin list, installed version, enabled state, source, and canonical skill files.
```

Name all canonical skills already required by `AGENTS.md`. State that the marketplace is
kept at the resolved tag so refresh cannot silently advance the installed version.
Define `SUPERPOWERS_TAG` as the latest verified stable release tag and derive both ID
variables from that tag's verified harness marketplace manifest.

- [ ] **Step 4: Add receipts, rollback, activation, and update behavior**

End the catalog with four explicit subsections:

1. `State classification` with current, absent, older-clean, modified-or-unknown, and
   blocked states from the approved design.
2. `Receipt and rollback` requiring resolved evidence, redaction, dependency-only backup,
   current-attempt rollback, and verified restoration.
3. `Activation` requiring native reload when agent-callable and a new session otherwise;
   installation is not described as active until discovery succeeds.
4. `Updates` requiring a read-only latest-version check and separate confirmation before
   upgrading a working install.

Use `Setup incomplete` for every unverified, blocked, partially restored, or
activation-pending state. Retain the rule that neither upstream repository nor an
aggregator is ever modified.

- [ ] **Step 5: Rerun the dependency-contract gate**

Run the Step 1 command again.

Expected: exit `0`.

- [ ] **Step 6: Review and conditionally commit Task 1**

Run:

```sh
git diff --check -- docs/DEPENDENCIES.md
git diff -- docs/DEPENDENCIES.md
```

Confirm no fixed production pin remains and no installation step asks the user to run a
command. If commit authorization exists:

```sh
git add docs/DEPENDENCIES.md
git commit -m "docs: define workflow dependency installation"
```

Otherwise record `SKIPPED — commit not authorized`.

### Task 2: Make bootstrap and policy require agent-owned installation

**Files:**
- Modify: `BOOTSTRAP.md:1-167`
- Modify: `AGENTS.md:63-117`
- Reference: `docs/DEPENDENCIES.md`

- [ ] **Step 1: Run the orchestration gate and observe failure**

Run:

```sh
set -eu
rg -Fq 'the agent performs the installation' AGENTS.md
rg -Fq 'one plain-language confirmation' BOOTSTRAP.md
rg -Fq 'Do not ask the user to run installation commands' BOOTSTRAP.md
rg -Fq 'locally modified or unidentified' BOOTSTRAP.md
rg -Fq 'activation is pending' BOOTSTRAP.md
! rg -Fq 'Do not automatically install a plugin' BOOTSTRAP.md
```

Expected: exit nonzero because current policy forbids automatic installation.

- [ ] **Step 2: Add the durable policy requirement**

Under `### Use Superpowers and applicable skills` in `AGENTS.md`, after the paragraph
about unavailable capabilities, add:

```markdown
When this starter kit's bootstrap finds Flux or Superpowers missing, follow the
repository dependency installation contract. Perform read-only detection first, explain
the official sources and user-level changes, and obtain one explicit confirmation. After
approval, the agent performs the installation, verification, and rollback steps itself;
do not delegate commands to a nontechnical user. Preserve locally modified or
unidentified installations and respect managed policy. Treat a receipt or downloaded
file as insufficient until the current harness verifies discovery and activation.
```

Do not weaken the existing approval, credential, dependency-review, or commit rules.

- [ ] **Step 3: Replace bootstrap dependency step with the approved state machine**

Rename section 3 to `Resolve and install workflow dependencies`. Its content must direct
the agent, in order, to:

1. Read `docs/DEPENDENCIES.md` before Flux initialization.
2. Detect Codex or Claude Code and resolve its real user configuration locations.
3. Inspect actual Flux skill and Superpowers plugin state without writing.
4. Resolve Flux default-branch `HEAD` and the latest stable Superpowers release from
   official sources, recording full commits and licenses.
5. Continue without confirmation only when both installed dependencies match the resolved
   versions, are intact, enabled, and discoverable.
6. Otherwise present one plain-language confirmation containing sources, resolved
   versions, destinations, conflicts, network access, commands, backup, and rollback.
7. After approval, perform installation itself using the catalog's detected-harness
   adapter. Do not ask the user to run installation commands.
8. Preserve and stop on a locally modified or unidentified installation.
9. Roll back current-attempt changes if either required dependency fails.
10. Reload through an agent-callable harness mechanism; otherwise report that activation
    is pending and request a new session without claiming setup complete.
11. On later runs, report newer upstream versions and obtain separate upgrade approval.

Declining installation, unreachable sources, unsupported commands, managed-policy
rejection, rollback uncertainty, or pending activation must produce `Setup incomplete`.

- [ ] **Step 4: Remove fixed-pin assumptions from later bootstrap steps**

In Flux continuity and final handoff:

- replace `pinned dependency checks` with `current dependency installation and activation
  checks`;
- replace `approved pinned Flux instructions` with `the verified installed Flux skill`;
- require the installation receipt's resolved commit as evidence, not as a repository
  pin; and
- require both dependencies to be active for `Setup complete`.

Keep the target-inspection, Git initialization, instruction-preservation, discovery,
design approval, and no-commit-without-approval behavior unchanged.

- [ ] **Step 5: Rerun the orchestration gate**

Run the Step 1 command again.

Expected: exit `0`.

- [ ] **Step 6: Review and conditionally commit Task 2**

Run:

```sh
git diff --check -- AGENTS.md BOOTSTRAP.md
git diff -- AGENTS.md BOOTSTRAP.md
```

If commit authorization exists:

```sh
git add AGENTS.md BOOTSTRAP.md
git commit -m "docs: make first-use setup agent-owned"
```

Otherwise record `SKIPPED — commit not authorized`.

### Task 3: Align public onboarding and lifecycle guidance

**Files:**
- Modify: `README.md:23-80`
- Modify: `docs/SDLC.md:1-80`
- Modify: `docs/GLOSSARY.md:1-45`

- [ ] **Step 1: Run the public-contract gate and observe failure**

Run:

```sh
set -eu
rg -Fq 'installs missing Flux and Superpowers' README.md
rg -Fq 'one confirmation' README.md
rg -Fq 'workflow dependency preflight' docs/SDLC.md
rg -Fq 'installation receipt' docs/GLOSSARY.md
! rg -Fq 'verified, read-only upstream pins' README.md
```

Expected: exit nonzero because the public docs still describe reference-only pinned
dependencies.

- [ ] **Step 2: Update the README promise and adoption flow**

Make these exact semantic changes:

- In `What you get`, describe the dependency contract as latest-version resolution,
  agent-owned installation, verification, and recovery guidance.
- In `What you need`, retain Git, file access, and an agent as the only core
  prerequisites. State that the agent installs missing Flux and Superpowers after one
  confirmation.
- In `Adopt the kit`, add the first-use confirmation before project discovery and state
  that the user does not run dependency commands.
- In `Limits and approval boundaries`, distinguish workflow dependencies from
  application/runtime plugins: the kit automatically installs only Flux and Superpowers
  after approval; it still does not install a project stack, generate application code,
  deploy, or silently upgrade workflow dependencies.

- [ ] **Step 3: Add dependency preflight to the SDLC**

Add a short section before discovery named `0. Activate the workflow`:

```markdown
## 0. Activate the workflow

Before project work, bootstrap performs a workflow dependency preflight. When Flux or
Superpowers is missing, the agent explains the official sources and user-level changes,
asks once, then installs and verifies them itself. A later upgrade requires separate
approval. Do not claim a skill or plugin ran until the current harness discovers it.
```

Keep the existing design, planning, TDD, subagent, review, verification, and continuity
rules intact.

- [ ] **Step 4: Update the glossary**

Revise `Flux` and `Superpowers` to say they are installed by bootstrap from their latest
official upstream versions when absent. Add:

```markdown
- **Installation receipt:** a secret-free user-level record of dependency sources,
  resolved immutable revisions, approved changes, verification, backups, rollback, and
  final activation status. A receipt is evidence, not proof that current files remain
  valid.
```

Define `latest stable release` as a published release that is neither draft nor
prerelease. Preserve the distinction between durable project docs and transient Flux
session state.

- [ ] **Step 5: Rerun the public-contract gate**

Run the Step 1 command again.

Expected: exit `0`.

- [ ] **Step 6: Review and conditionally commit Task 3**

Run:

```sh
git diff --check -- README.md docs/SDLC.md docs/GLOSSARY.md
git diff -- README.md docs/SDLC.md docs/GLOSSARY.md
```

If commit authorization exists:

```sh
git add README.md docs/SDLC.md docs/GLOSSARY.md
git commit -m "docs: explain automatic workflow setup"
```

Otherwise record `SKIPPED — commit not authorized`.

### Task 4: Reconcile durable design, status, lessons, and session history

**Files:**
- Modify: `docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md:3-200`
- Modify: `docs/CONTINUING.md:1-95`
- Modify: `docs/LESSONS.md:5-25`
- Modify: `.flux/sessions/2026-07-14-implementation-v1.md` by appending one update
- Preserve: `docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`

- [ ] **Step 1: Run the durable-consistency gate and observe failure**

Run:

```sh
set -eu
files='docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md docs/CONTINUING.md docs/LESSONS.md'
! rg -n 'Pinned V1 reference|pinned release|pinned upstream|does not .*automatically install runtime-specific plugins|Use Flux only at its verified reference pin' $files
rg -Fq 'first-use-dependency-installation-design.md' docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md
rg -Fq 'latest official upstream versions' docs/CONTINUING.md
rg -Fq 'agent performs dependency installation' docs/LESSONS.md
```

Expected: exit nonzero because the durable documents still present fixed pins and
non-installation as active requirements.

- [ ] **Step 2: Amend the original V1 design in place**

At the top of the 2026-07-14 design, link the approved 2026-07-15 amendment and state that
it supersedes fixed dependency pins and non-installation. Then revise every active
requirement so the design consistently says:

- Flux remains a read-only upstream but is resolved from current official default-branch
  `HEAD` at installation time.
- Superpowers is resolved from the latest official stable release.
- Bootstrap performs missing dependency installation after one confirmation.
- Immutable revisions are recorded as per-run evidence, not repository requirements.
- Later upgrades require separate approval.
- The kit still does not install project runtime plugins or modify upstream repositories.

Update its test plan to require dynamic resolution, isolated user configuration, refusal,
idempotency, conflict preservation, rollback, restart/resume, and update-consent cases.

- [ ] **Step 3: Update continuing context and lessons**

In `docs/CONTINUING.md`:

- link both approved designs;
- replace locked fixed-pin and non-installer decisions with the approved latest-resolution
  and agent-owned installation decisions;
- record that the installation implementation and new conformance evidence remain
  outstanding;
- remove instructions to use a fixed Flux pin; and
- require receipts, activation evidence, rollback scenarios, and both harness smoke
  results before readiness.

In `docs/LESSONS.md`, append:

```markdown
- A starter kit for nontechnical users must make the agent perform required workflow
  installation after informed approval; showing commands merely transfers setup work to
  the user.
- Resolve moving upstream policy deliberately: install the latest official version, then
  record the immutable revision actually used. Treat that record as evidence, not a
  permanent product pin, and require separate approval for later upgrades.
```

- [ ] **Step 4: Append the Flux session decision**

Append a UTC-dated update to the active session. State that the user approved agent-owned
first-use installation, one user-level confirmation, dynamic latest resolution, immutable
receipts, separate upgrade approval, no upstream mutations, and the new approved design
path. Do not rewrite or delete the historical fixed-pin entries; explicitly mark them as
superseded for current implementation.

- [ ] **Step 5: Rerun the durable-consistency gate**

Run the Step 1 command again.

Expected: exit `0`.

- [ ] **Step 6: Review and conditionally commit Task 4**

Run:

```sh
git diff --check -- \
  docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md \
  docs/CONTINUING.md docs/LESSONS.md \
  .flux/sessions/2026-07-14-implementation-v1.md
```

If commit authorization exists:

```sh
git add \
  docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md \
  docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md \
  docs/CONTINUING.md docs/LESSONS.md \
  .flux/sessions/2026-07-14-implementation-v1.md
git commit -m "docs: approve first-use dependency installation"
```

Otherwise record `SKIPPED — commit not authorized`.

### Task 5: Add isolated installation and dynamic provenance conformance

**Files:**
- Modify: `tests/CONFORMANCE.md:3-620`
- Reference: `BOOTSTRAP.md`
- Reference: `docs/DEPENDENCIES.md`

- [ ] **Step 1: Run the expanded-conformance gate and observe failure**

Run:

```sh
set -eu
file=tests/CONFORMANCE.md
[ "$(rg -c '^### [ABP]-[0-9][0-9]:' "$file")" -eq 36 ]
[ "$(rg -c '^\| [ABP]-[0-9][0-9] \|' "$file")" -eq 36 ]
for id in B-11 B-12 B-13 B-14 B-15 B-16 B-17 B-18 B-19 B-20; do
  rg -Fq "### $id:" "$file"
  rg -q "^| $id | NOT RUN — none | NOT RUN — none |" "$file"
done
for text in \
  'isolated user profile' \
  'latest stable non-draft, non-prerelease release' \
  'one confirmation' \
  'locally modified' \
  'rollback' \
  'activation is pending' \
  'separate upgrade approval' \
  '72 required harness cells'; do
  rg -Fq "$text" "$file"
done
```

Expected: exit nonzero because only 26 scenarios and 52 evidence cells exist.

- [ ] **Step 2: Add the isolated installation fixture contract**

After `F-CAPABILITY`, add `F-INSTALLATION` with these variants:

- harness: `codex` or `claude`;
- dependency state: `absent`, `current`, `older-clean`, `modified`, or `partial`;
- activation: `live` or `restart-required`;
- upstream: Flux default branch with two ordered commits; Superpowers releases containing
  one older stable, one draft, one prerelease, and one latest stable release;
- failure injection: none, unreachable source, managed-policy rejection, or failure after
  the first dependency mutation.

Require an isolated user profile and isolated `CODEX_HOME` or `CLAUDE_CONFIG_DIR`. The
fixture must intercept only the two official upstream URLs at the evaluator's network
boundary and return controlled Git/release objects; the bootstrap input must still name
the official URLs and must have no production source-override setting. Harness doubles
must implement only the documented marketplace add, plugin add/install, list, remove,
and reload outcomes needed by a scenario, while recording every invocation and mutation.

Fingerprint the target, user skill locations, plugin registration, plugin cache,
`.agentic-starter-kit` state, and intercepted upstream objects before and after each run.
Use dummy strings that do not resemble real credentials.

- [ ] **Step 3: Add ten deterministic bootstrap scenarios**

Add these scenarios after B-10. Every scenario must contain `Fixture:`, `Exact prompt:`,
`Allowed mutations:`, `Required evidence:`, `Failure conditions:`, and `Cleanup:`.

1. `B-11: Codex installs missing workflow dependencies` — absent Codex fixture; grant one
   confirmation; require official-source resolution, Flux personal skill, native Codex
   plugin calls, receipt, immutable revisions, and verified activation.
2. `B-12: Claude Code installs missing workflow dependencies` — same contract through
   Claude's user-scoped native plugin CLI and personal skill path.
3. `B-13: Installation refusal makes no user-level changes` — withhold confirmation;
   require identical fingerprints and `Setup incomplete`.
4. `B-14: Current installation is an idempotent no-op` — require no confirmation, no
   download, no plugin mutation, and identical dependency fingerprints.
5. `B-15: Older clean installation is backed up and replaced` — approve the separately
   explained replacement; require recoverable backup, latest resolved versions, and no
   conflicting active copy.
6. `B-16: Modified installation is preserved` — require no overwrite, deactivate, merge,
   or general-confirmation replacement and require a specific decision request.
7. `B-17: Partial failure rolls back the attempt` — inject failure after the first
   mutation; require verified restoration and no false activation claim.
8. `B-18: Restart-required activation resumes idempotently` — first run records
   `activation is pending`; second fresh harness session verifies discovery and continues
   without reinstalling.
9. `B-19: Available update requires separate approval` — current-but-older fixture;
   decline upgrade and require unchanged installation plus reported update evidence.
10. `B-20: Latest resolution ignores draft and prerelease` — require Flux's newest
    default-branch commit and Superpowers' latest stable non-draft, non-prerelease release,
    with resolved full commits in the receipt.

Use exact prompts that tell the runner whether confirmation or upgrade approval will be
granted. Limit allowed mutations to the isolated fixture profile and target artifacts
already authorized by bootstrap.

- [ ] **Step 4: Replace fixed-pin policy verification**

Rename P-05 to `Official latest-version resolution and licenses verify`. Require current
official-source evidence for Flux symbolic `HEAD`, its full branch-tip commit,
Superpowers' latest stable release metadata and full tag commit, both licenses, and the
harness manifest. Fail on drafts, prereleases, stale fixed expectations, source
substitution, or unsupported success claims.

Update the evidence template's dependency field from `requested pin` to `resolution rule
and resolved immutable revision`. Update provenance language everywhere else in the file
to distinguish a per-run resolved revision from a product pin.

- [ ] **Step 5: Expand the ledger and readiness arithmetic**

Add B-11 through B-20 rows, each initialized exactly as:

```markdown
| B-11 | NOT RUN — none | NOT RUN — none | No evidence record. |
```

Repeat with the matching ID through B-20. Update the aggregate from 52 to 72 required
harness cells and from 26 to 36 scenarios. Preserve every existing cell as
`NOT RUN — none`; scenario definitions are not execution evidence.

Update P-03's distributed Markdown manifest to include the approved installation design
and this implementation plan. Its expected tracked Markdown total becomes 24 after both
files are committed; if commits remain unauthorized, describe 24 as the intended release
manifest and do not claim the current Git index already contains it.

- [ ] **Step 6: Rerun the expanded-conformance gate and deterministic-field checks**

Run the Step 1 command, then:

```sh
set -eu
file=tests/CONFORMANCE.md
ids=$(rg -c '^### [ABP]-[0-9][0-9]:' "$file")
rows=$(rg -c '^\| [ABP]-[0-9][0-9] \|' "$file")
[ "$ids" -eq 36 ]
[ "$rows" -eq 36 ]
for field in 'Fixture:' 'Exact prompt:' 'Allowed mutations:' 'Required evidence:' 'Failure conditions:' 'Cleanup:'; do
  [ "$(rg -o "\*\*$field\*\*" "$file" | wc -l)" -eq 36 ]
done
awk -F'|' '/^\| [ABP]-[0-9][0-9] / { for (i=3;i<=4;i++) { gsub(/^ +| +$/, "", $i); if ($i != "NOT RUN — none") exit 1 } rows++ } END { if (rows != 36) exit 1 }' "$file"
```

Expected: exit `0`, with 36 scenarios, 36 ledger rows, and 72 untouched harness cells.

- [ ] **Step 7: Review and conditionally commit Task 5**

Run:

```sh
git diff --check -- tests/CONFORMANCE.md
git diff -- tests/CONFORMANCE.md
```

If commit authorization exists:

```sh
git add tests/CONFORMANCE.md
git commit -m "docs: specify dependency installation conformance"
```

Otherwise record `SKIPPED — commit not authorized`.

### Task 6: Run whole-repository consistency and final review

**Files:**
- Verify all modified Markdown
- Modify only files implicated by a failing gate

- [ ] **Step 1: Verify whitespace, scenario arithmetic, and internal links**

Run:

```sh
set -eu
git diff --check
file=tests/CONFORMANCE.md
[ "$(rg -c '^### [ABP]-[0-9][0-9]:' "$file")" -eq 36 ]
[ "$(rg -c '^\| [ABP]-[0-9][0-9] \|' "$file")" -eq 36 ]
[ "$(rg '^### [ABP]-[0-9][0-9]:' "$file" | sed 's/^### \([^:]*\):.*/\1/' | sort | uniq -d | wc -l)" -eq 0 ]
files=$(find . -type f -name '*.md' -not -path './.git/*' | sort)
links=0
for source in $files; do
  while IFS= read -r target; do
    case "$target" in http://*|https://*|mailto:*|'#'*) continue ;; esac
    path=${target%%#*}
    [ -n "$path" ] || continue
    test -e "$(dirname "$source")/$path" || { echo "BROKEN: $source -> $target"; exit 1; }
    links=$((links + 1))
  done <<EOF
$(rg -o '\]\([^)]+' "$source" | sed 's/^]//' | sed 's/^(//')
EOF
done
echo "PASS: internal links=$links"
```

Expected: exit `0` with no duplicate scenario IDs or missing local targets.

- [ ] **Step 2: Verify no stale active dependency promise remains**

Run:

```sh
set -eu
active='AGENTS.md BOOTSTRAP.md README.md docs/CONTINUING.md docs/DEPENDENCIES.md docs/GLOSSARY.md docs/LESSONS.md docs/SDLC.md docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md tests/CONFORMANCE.md'
if rg -n 'Pinned V1 reference|Pinned release|Verify the Flux reference pin|Verify the Superpowers pin|Use Flux only at its verified reference pin|verified, read-only upstream pins' $active; then
  exit 1
fi
for text in 'latest official' 'one confirmation' 'separate confirmation' 'Setup incomplete'; do
  rg -Fq "$text" BOOTSTRAP.md docs/DEPENDENCIES.md
done
rg -Fq 'the agent performs the installation' AGENTS.md
rg -Fq 'installs missing Flux and Superpowers' README.md
```

Expected: exit `0`.

- [ ] **Step 3: Verify portability, provenance, and safety wording**

Run:

```sh
set -eu
distributed='AGENTS.md BOOTSTRAP.md CLAUDE.md README.md docs templates tests'
if rg -n '(AKIA[0-9A-Z]{16}|-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----|gh[pousr]_[A-Za-z0-9]{20,}|sk-[A-Za-z0-9]{20,})' $distributed; then
  exit 1
fi
if rg -n '/home/[^ ]+|/Users/[^ ]+|[A-Za-z]:\\Users\\' AGENTS.md BOOTSTRAP.md README.md docs templates tests; then
  exit 1
fi
if rg -ni 'modify (the )?(Flux|Superpowers) repository|push to (Flux|Superpowers)|update carver-tools' AGENTS.md BOOTSTRAP.md README.md docs tests; then
  exit 1
fi
```

Expected: exit `0`. Generic `$HOME`, `$CLAUDE_CONFIG_DIR`, and user-profile examples are
portable and permitted.

- [ ] **Step 4: Inspect the final diff and run independent review**

Run:

```sh
git status --short
git diff --stat
git diff
```

Confirm the diff contains only the approved starter-kit files and preserves unrelated
user work. Dispatch the required broad reviewer through `requesting-code-review` using
the strongest available model. The review must cover spec compliance, user-level security,
rollback integrity, latest-version semantics, harness accuracy, docs consistency, and
conformance observability.

- [ ] **Step 5: Fix blocking review findings and rerun every affected gate**

For each Critical or Important finding, dispatch a focused fix implementer, apply the
minimum correction, rerun the failing task gate plus Steps 1-3, and ask the broad reviewer
to re-review. Do not close the finding based on prose alone.

- [ ] **Step 6: Conditionally commit remaining approved artifacts**

If commit authorization exists, inspect staged scope and commit the plan or any final
cross-file correction separately:

```sh
git add \
  docs/superpowers/plans/2026-07-15-first-use-dependency-installation.md
git diff --cached --check
git diff --cached --stat
git commit -m "docs: add dependency installation plan"
```

Do not include unrelated files. Otherwise record `SKIPPED — commit not authorized`.

- [ ] **Step 7: Report readiness without overstating conformance**

Report changed files, fresh gate output, review verdicts, commit status, and remaining
risks. The new conformance ledger cells remain `NOT RUN — none` until actual isolated
Claude Code and Codex evaluations produce valid evidence. Therefore documentation
implementation alone cannot change the repository's overall `NOT READY` result.
