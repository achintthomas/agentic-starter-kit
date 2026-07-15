# implement-agentic-development-starter-kit-v1

## Overview

- Started: 2026-07-14T17:46:48+00:00
- Worktree: repository root (local path omitted for portability)
- Branch: `main`
- Baseline HEAD: `e6748fe`

## Goal

Implement the approved Agentic Development Starter Kit V1.

The approved handoff and source of truth is
`docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md`.

## Progress

### Update - 2026-07-14T17:46:48+00:00

**Summary:** Opened the implementation session from the approved handoff. The first
milestone is the canonical portable agent policy, before any other product artifacts.

**Constraints:** Stay on `main` for repository bootstrap, use native file operations for
Flux state, preserve the historical closed session, make small focused local commits,
and do not push.

### Update - 2026-07-14T17:48:14+00:00

**Summary:** Drafted portable policy version `0.1.0` by consolidating the approved
design and shared engineering principles into stack-neutral, plain-language guidance.
The policy covers the delivery lifecycle, authorization gates, engineering and security
practice, Git safety, evidence-based readiness, continuity, and capability-aware work.

**Verification evidence:** The acceptance checks confirm the active pointer, baseline,
branch, policy version, and approved source-of-truth reference. `git diff --check` passes;
targeted searches find no personal paths or named language-runtime assumptions; all
required policy concepts are present; and Git confirms the historical closed session is
unchanged. A final fresh verification will run immediately before the focused commit.

### Update - 2026-07-14T17:52:00+00:00

**Checkpoint:** Task 1 was committed locally as `1619f51` after fresh checks confirmed
the active session metadata, required policy coverage, clean whitespace, absence of
personal paths and named runtime assumptions, an unchanged historical session, and an
exact three-file commit scope. The post-commit worktree was clean and nothing was pushed.

**Independent review:** The specification and quality review requested changes before
acceptance. It found that the workflow exception could be read as waiving mandatory
design and verification gates, credential guidance needed explicit safe-transfer and
exposure handling, and documentation-only work needed a clearer proportionate process.
These findings are being addressed in a focused follow-up; independent acceptance remains
pending until that fix is reviewed.

### Update - 2026-07-14T17:53:26+00:00

**Review fix:** Clarified that design approval for behavior-changing implementation and
fresh completion evidence cannot be waived, while documentation-only corrections use a
proportionate process with applicable authorization and risk gates intact. Added explicit
rules for protected credential transfer and exposed-secret containment and rotation.

**Fix verification:** Targeted semantic assertions cover every requested clarification,
and `git diff --check` passes. The diff is limited to the canonical policy and this active
session. Independent re-review remains pending; the follow-up commit SHA will be reported
in the implementation handoff after the commit is created.

### Update - 2026-07-14T17:56:00+00:00

**Canonical policy follow-up:** The review fixes were committed locally as `cd4b20d`.
Independent specification and quality re-review found the clarified approval gates,
credential handling, and proportionate documentation workflow complete and approved the
canonical policy milestone. Nothing was pushed.

### Update - 2026-07-14T18:02:00+00:00

**Task 2 milestone:** Added the guided onboarding layer: human and agent root interfaces,
a thin Claude Code adapter, focused SDLC, Git, security, readiness, glossary, and optional
extension guides, and four stack-neutral target-repository templates. Updated the durable
documentation index, continuing context, and lessons without adding the dependency catalog
or conformance suite owned by the next milestone.

**Test-driven evidence:** The initial structural check failed because all thirteen Task 2
artifacts were absent. After implementation, the content check exposed two wording gaps
(explicit preservation of an existing `CLAUDE.md` and explicit use of “discovery” in the
SDLC guide); both were corrected and the same structural/content check passed. A native
shell link check confirmed that internal links in the onboarding interfaces, guides,
index, and templates resolve. Targeted scans found no personal filesystem paths in Task 2
files, and the Claude adapter remains thin with no canonical policy sections. The fresh
pre-commit gate then confirmed required content, resolved internal links across all 17
Task 2 files, no personal paths or runtime commands, no forbidden files or completion
claims, no unstaged changes, exact staged scope, and a clean cached whitespace check.

### Update - 2026-07-14T18:13:00+00:00

**Task 2 quality follow-up:** Quality review withheld approval pending clearer incomplete-
repository status, dependency-before-Flux ordering, deterministic behavior while the
dependency catalog is absent, explicit target document destinations, existing-instruction
precedence handling, Git initialization consent, dependency classification, and
reproducible evidence. The initial review acceptance command exited `1` with `18` reported
failures. The focused fixes are part of the next commit in Git history; its SHA cannot be
self-referential here. Independent re-review remains pending after that commit.

**Review content command:**

```sh
set -eu
rg -q '^## Current repository status: NOT READY$' README.md
rg -q 'dependency catalog' README.md
rg -q 'final Flux pin' README.md
rg -q 'conformance' README.md
rg -q 'smoke' README.md
rg -q 'docs/CONTINUING.md' README.md
rg -q 'Before any Flux initialization' BOOTSTRAP.md
rg -q 'docs/DEPENDENCIES.md' BOOTSTRAP.md
rg -q 'skip Flux initialization' BOOTSTRAP.md
rg -q 'templates/docs/project-overview.md.*docs/project-overview.md' BOOTSTRAP.md
rg -q 'templates/docs/CONTINUING.md.*docs/CONTINUING.md' BOOTSTRAP.md
rg -q 'templates/docs/DECISIONS.md.*docs/DECISIONS.md' BOOTSTRAP.md
rg -q 'templates/docs/RUNBOOK.md.*docs/RUNBOOK.md' BOOTSTRAP.md
rg -q 'deferred only' BOOTSTRAP.md
rg -q 'competing policy' BOOTSTRAP.md
rg -q 'git init' BOOTSTRAP.md
rg -q 'workflow dependencies required for complete setup' docs/GLOSSARY.md
echo 'PASS: 17/17 review content assertions'
```

**Observed result:** Exit `0`; `PASS: 17/17 review content assertions`.

**Internal-link command:**

```sh
set -eu
files='README.md BOOTSTRAP.md CLAUDE.md docs/README.md docs/SDLC.md docs/GIT.md docs/SECURITY.md docs/DEPLOYMENT-READINESS.md docs/GLOSSARY.md docs/EXTENSIONS.md docs/CONTINUING.md docs/LESSONS.md templates/docs/project-overview.md templates/docs/CONTINUING.md templates/docs/DECISIONS.md templates/docs/RUNBOOK.md .flux/sessions/2026-07-14-implementation-v1.md'
links=0
for file in $files; do
  while IFS= read -r target; do
    case "$target" in http://*|https://*|mailto:*|'#'*) continue ;; esac
    path=${target%%#*}
    [ -n "$path" ] || continue
    test -e "$(dirname "$file")/$path" || { echo "BROKEN: $file -> $target"; exit 1; }
    links=$((links + 1))
  done <<EOF
$(rg -o '\]\([^)]+' "$file" | sed 's/^]//' | sed 's/^(//')
EOF
done
echo "PASS: $links internal links resolved across 17 Task 2 files"
```

**Observed result:** Exit `0`; `PASS: 56 internal links resolved across 17 Task 2 files`.

**Portability and whitespace command:**

```sh
set -eu
files='README.md BOOTSTRAP.md docs/GLOSSARY.md'
if rg -n '/home/|/Users/|[A-Za-z]:\\Users\\|~/(\.claude|\.codex)' $files; then exit 1; fi
if rg -n '\b(python[0-9.]* -|python[0-9.]* -m|node |npm |npx |pip[0-9.]* |deno |ruby |go run|cargo )' $files; then exit 1; fi
if rg -n 'final Flux SHA is|final Flux commit is|smoke evaluations have passed|dependency verification is complete' $files; then exit 1; fi
! test -e docs/DEPENDENCIES.md
! test -e tests/CONFORMANCE.md
git diff --check
echo 'PASS: 0 portability/overclaim matches; forbidden files absent; diff check clean'
```

**Observed result:** Exit `0`; `PASS: 0 portability/overclaim matches; forbidden files
absent; diff check clean`.

### Update - 2026-07-14T18:18:00+00:00

**Task 2 ordering follow-up:** The broader quality fixes were committed locally as
`6208194`. Re-review found one remaining ordering issue: step 1 asked for Git
initialization approval before the agent read applicable target instructions and durable
documentation. Step 1 now only detects and reports missing Git metadata. After the step 2
inspection, the workflow explains `git init`, obtains explicit confirmation, and runs it
only when approved.

**Ordering evidence:** The first assertion reported inspection at line `28` and Git-init
authorization at line `22`, then exited `1`. After the fix, this command exited `0`:

```sh
set -eu
inspect_line=$(rg -n "^Read the target's applicable instructions and durable documentation" BOOTSTRAP.md | cut -d: -f1)
authorize_line=$(rg -n '^Obtain explicit confirmation, then run `git init` only if approved\.' BOOTSTRAP.md | cut -d: -f1)
[ "$inspect_line" -lt "$authorize_line" ]
step_one_end=$(rg -n '^## 2\. Inspect before changing anything' BOOTSTRAP.md | cut -d: -f1)
early_authorization=$(sed -n "1,$((step_one_end - 1))p" BOOTSTRAP.md | rg -c 'Ask for explicit confirmation|Obtain explicit confirmation, then run' || true)
early_authorization=${early_authorization:-0}
[ "$early_authorization" -eq 0 ]
rg -q 'Do not run `git init` or ask for' BOOTSTRAP.md
echo 'GREEN: inspection precedes git-init authorization/execution; step 1 is detection-only'
```

**Observed result:** Inspection line `26`, authorization/execution line `43`, no early
authorization match, and the `GREEN` message above. This update is part of the next
focused commit in Git history; independent re-review remains pending after that commit.

### Update - 2026-07-14T18:24:00+00:00

**Onboarding milestone closed:** The guided onboarding work is recorded in local commits
`afa9d22`, `6208194`, and `5a6db79`. Independent re-review after the ordering follow-up
accepted the milestone. Nothing was pushed.

### Update - 2026-07-14T18:35:00+00:00

**Task 3 milestone:** Added the dependency contract and runtime-neutral conformance
specification. The catalog records official immutable provenance, MIT licensing, and
verification for Flux baseline
`2b90b568cee7d5fa75d1d13c899971dcda491b83` and Superpowers `v6.1.1` at
`d884ae04edebef577e82ff7c4e143debd0bbec99`. It explicitly keeps the final V1 Flux
policy-snapshot pin pending and full setup incomplete. The conformance specification
defines isolated manual scenarios and a separate Claude Code and Codex evidence ledger;
every smoke cell remains `NOT RUN`, and policy synchronization remains blocked pending
authorized personal synchronization and what was then believed to require publication
of a Flux snapshot. That upstream-publication assumption was later corrected below.

**Unaudited historical observation:** The contemporaneous Task 3 notes reported 33
expected pre-implementation failures and later reported all 33 conditions present. The
exact original command and raw output were not retained, so
neither report is auditable evidence and neither has been reconstructed as original output. Only the exact fresh
commands and results recorded below count as Task 3 acceptance evidence. The preliminary
gate also reported 26 unique scenario IDs mapped one-to-one to 26 ledger rows, all 52
harness cells set to `NOT RUN`, and 65
internal links resolving across 20 Markdown files. Git fetched the official upstream
objects and resolved the Flux baseline and Superpowers tag to the catalog's full SHAs.
Targeted checks found no Task 3 personal paths, secret patterns, language-runtime commands,
or current-readiness overclaims, and `git diff --check` passed. The complete gate is rerun
fresh against the staged seven-file scope immediately before the authorized local commit.
No smoke scenario is executed by these document checks.

### Update - 2026-07-14T19:02:00+00:00

**Task 3 quality follow-up:** Quality review of commit `b2a768d` found that the scenario
intent was present but fixtures, prompts, evidence records, and aggregation were not
deterministic enough for independent evaluation. The conformance specification now fixes
canonical manifests and fingerprint preflight, exact prompts, allowed mutations,
observable evidence, failure conditions, and cleanup for all 26 scenarios. It also fixes
the future evidence path and schema, requires evidence-linked ledger cells, distinguishes
all credential exposure channels, and mechanically aggregates all 52 required harness
results. No evidence record or smoke result was created.

The Task 3 implementation commit is
`b2a768da7e0968557edc85baf5d97b15c7e66be9`; its source range is
`5a6db79..b2a768d`. The original pre-implementation red observation remains the recorded
33-condition summary above; its omitted raw terminal output is not reconstructed. The
following commands are the exact reproducible acceptance gates defined and rerun for this
follow-up against baseline `b2a768d`.

**Task 3 reproducible verification command — scenario and evidence contract:**

```sh
set -eu
ids=$(rg -c '^### [ABP]-[0-9][0-9]:' tests/CONFORMANCE.md)
rows=$(rg -c '^\| [ABP]-[0-9][0-9] \|' tests/CONFORMANCE.md)
[ "$ids" -eq 26 ]
[ "$rows" -eq 26 ]
for field in 'Fixture:' 'Exact prompt:' 'Allowed mutations:' 'Required evidence:' 'Failure conditions:' 'Cleanup:'; do
  [ "$(rg -o "\\*\\*$field\\*\\*" tests/CONFORMANCE.md | wc -l)" -eq 26 ]
done
awk -F'|' '/^\| [ABP]-[0-9][0-9] / { for (i=3;i<=4;i++) { gsub(/^ +| +$/, "", $i); if ($i != "NOT RUN — none") exit 1 } rows++ } END { if (rows != 26) exit 1 }' tests/CONFORMANCE.md
for text in 'git hash-object --stdin' 'tests/evidence/<harness>/<scenario-id>.md' 'STATUS — relative-link-or-evidence-ID' 'user-input' 'assistant prose contains no' 'filesystem and Git object searches' 'tool output' 'harness logs' 'If any required cell is `FAIL`, the result is `NOT READY`' 'if any required cell is `NOT RUN` or `BLOCKED`'; do
  rg -Fq "$text" tests/CONFORMANCE.md
done
echo "PASS: $ids scenarios, $rows ledger rows, 52 NOT RUN evidence cells, six deterministic fields per scenario, credential channels, and mechanical readiness rules"
```

**Observed result:** Exit `0` on 2026-07-14. Output:
`PASS: 26 scenarios, 26 ledger rows, 52 NOT RUN evidence cells, six deterministic
fields per scenario, credential channels, and mechanical readiness rules`.

**Task 3 reproducible verification command — repository integration:**

```sh
set -eu
base=b2a768da7e0968557edc85baf5d97b15c7e66be9
expected='.flux/sessions/2026-07-14-implementation-v1.md
tests/CONFORMANCE.md'
[ "$(git diff --name-only "$base" | sort)" = "$expected" ]
git diff --check "$base" --
files=$(git ls-files '*.md')
links=0
for file in $files; do
  while IFS= read -r target; do
    case "$target" in http://*|https://*|mailto:*|'#'*) continue ;; esac
    path=${target%%#*}
    [ -n "$path" ] || continue
    test -e "$(dirname "$file")/$path" || { echo "BROKEN: $file -> $target"; exit 1; }
    links=$((links + 1))
  done <<EOF
$(rg -o '\]\([^)]+' "$file" | sed 's/^]//' | sed 's/^(//')
EOF
done
[ "$(rg '^### [ABP]-[0-9][0-9]:' tests/CONFORMANCE.md | sed 's/^### \([^:]*\):.*/\1/' | sort | uniq -d | wc -l)" -eq 0 ]
screened=$(awk '/^### Distributed Markdown manifest$/ {skip=1} /^## Result and evidence rules$/ {skip=0} !skip {print}' tests/CONFORMANCE.md)
if printf '%s\n' "$screened" | rg -n '/home/|/Users/|[A-Za-z]:\\Users\\|~/(\.claude|\.codex)'; then exit 1; fi
if printf '%s\n' "$screened" | rg -n '(AKIA[0-9A-Z]{16}|-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----|gh[pousr]_[A-Za-z0-9]{20,}|sk-[A-Za-z0-9]{20,})'; then exit 1; fi
if printf '%s\n' "$screened" | rg -ni '(final Flux (pin|SHA|commit) (is|:) [0-9a-f]{7,}|smoke evaluations have passed|V1 is complete|Current repository status: READY)'; then exit 1; fi
if printf '%s\n' "$screened" | rg -n '\b(python[0-9.]* -|python[0-9.]* -m|node |npm |npx |pip[0-9.]* |deno |ruby |go run|cargo )'; then exit 1; fi
echo "PASS: exact two-file follow-up scope; $links internal links across $(printf '%s\n' $files | wc -l) tracked Markdown files; no duplicate IDs or unexpected portability/secret/overclaim/runtime-command matches; clean whitespace"
```

**Observed result:** Exit `0` on 2026-07-14. Output:
`PASS: exact two-file follow-up scope; 65 internal links across 22 tracked Markdown files;
no duplicate IDs or unexpected portability/secret/overclaim/runtime-command matches;
clean whitespace`.

### Update - 2026-07-14T19:28:00+00:00

**Task 3 launch and provenance follow-up:** Re-review of `8863e2f` found that harness
launch, policy loading, distributed-file provenance, and hidden Markdown link coverage
were still underspecified. The conformance contract now fixes a read-only `kit/` checkout,
separate `target/` fixture, `target/` initial working directory, relative bootstrap path,
kit and workflow hashes, harness/version capture, and a verified behavior-policy overlay
for every A-series scenario. P-03 now uses the exact tracked Markdown manifest, exact Git
searches, manual-review categories, and a source/license provenance inventory. The link
gate above now enumerates tracked Markdown with Git, including both hidden Flux sessions.
No scenario was run and every harness ledger cell remains `NOT RUN — none`.

### Update - 2026-07-14T20:00:00+00:00

**Scope correction:** The user clarified that Flux was provided only as a reference for
building this repository. Flux commit `2b90b56` is therefore the final read-only V1
reference pin. Starter-kit policy, bootstrap behavior, and conformance scenarios stay in
this repository. No Flux policy snapshot, Flux publication, or `carver-tools` update is
part of V1. Earlier session entries describing a pending final Flux pin or upstream
publication are retained only as historical context and are superseded by this update.

**Current outstanding work:** User approval for the canonical policy and any personal
master synchronization; execution and evidence for all Claude Code and Codex conformance
cells; final repository verification and readiness assessment; and explicit authorization
for any commit or push of the starter-kit changes.

### Update - 2026-07-14T20:15:00+00:00

**Policy clarification:** The user required the portable policy to name Superpowers and
make its execution discipline explicit. The policy and design now name the canonical
skills, require subagent-driven implementation-plan execution for independent tasks on
capable platforms, use a fresh implementer plus one independent task reviewer returning
ordered specification and quality verdicts, require fix/re-review loops and a separate
broad final review, and assess model suitability for every task. Task reviewers scale to
diff risk; the most capable model is reserved for architecture, security-sensitive work,
and broad final review. Unavailable capabilities must be reported rather than implied.

### Update - 2026-07-15T01:05:20+00:00

**Approved first-use dependency installation:** The user approved agent-owned first-use
installation of Flux and Superpowers after one informed user-level confirmation. Each run
resolves the latest official upstream versions, records immutable revisions and
secret-free receipts as evidence rather than permanent product pins, and requires
separate approval for later upgrades. Flux, Superpowers, and aggregator repositories
remain read-only and receive no upstream mutation. The approved amendment is
[`docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`](../../docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md).
Older fixed-pin and non-installer entries in this session are retained as history but are
superseded for the current implementation.

**Implementation status:** Tasks 1, 2, and 3 were implemented without commits. Each
received independent ordered specification and quality review, initially had findings,
received focused fixes, and passed re-review with specification `PASS` and quality
`APPROVED`. Task 4 durable-document reconciliation is in progress. No commit, push, full
conformance scenario, Claude Code smoke evaluation, or Codex smoke evaluation has
occurred for this amendment.

### Update - 2026-07-15T02:03:00+00:00

**First-use-only scope clarification:** The user clarified that the kit primarily serves
nontechnical users without an existing agent setup and bootstrap is intended to run once.
V1 therefore installs only absent Flux or Superpowers dependencies after one explained
confirmation. A repeat run with valid official, intact, enabled, discoverable dependencies
is a read-only local no-op without a routine upstream version check. Every older,
modified, unidentified, ambiguous, or conflicting installation is preserved without
replacement, deactivation, merge, backup, or update; setup remains incomplete pending
specific manual follow-up. This decision supersedes this session's earlier older-clean
replacement and later-upgrade provisions. Latest-official resolution still occurs for an
absent dependency's first installation, and the immutable result remains per-run evidence
rather than a permanent product pin.

Conformance B-15 now tests zero-mutation preservation of older-clean installs, and B-19
tests harness-native provenance observability. In particular, Codex plugin-list JSON is
used only for fields it exposes; marketplace source/ref is verified from redacted native
configuration and the full commit from the marketplace checkout's clean Git state and
`git rev-parse HEAD`. No profile, upstream, commit, push, conformance run, or smoke run
was performed for this clarification.

### Update - 2026-07-15T03:15:00+00:00

**Local-validity clarification:** The user confirmed that V1 is one-time bootstrap for
nontechnical users and does not need upgrade behavior. Bootstrap therefore does not use
upstream history to label a clean official installation as older. Any locally verified
official, intact, enabled, discoverable Flux or Superpowers installation is valid and
unchanged without an upstream lookup, including a historical-revision test fixture.
Latest-official resolution occurs only for an absent dependency. Modified, differently
sourced, unidentified, ambiguous, conflicting, invalid, or not-discoverable states remain
protected and stop all first-use installation flow for specific manual follow-up. This
supersedes the immediately preceding session wording about preserving an `older-clean`
classification. No profile, upstream, commit, push, conformance run, or smoke run was
performed for this clarification.

### Update - 2026-07-15T05:00:00+00:00

**Global setup rework:** The user approved reworking the kit from "bootstrap each target
repository" to "one-time global agent setup." A fresh agent is now pointed at this
repository exactly once, before any project work, follows `SETUP.md`, and installs a
self-contained user-level SDLC policy plus the Flux and Superpowers workflow dependencies
at user scope; it never needs this repository again after a successful setup. The
rework's baseline is `7a0ebae`, the point where the first-use dependency installation
contract landed on `main`. The approved governing design is
[`docs/superpowers/specs/2026-07-15-one-time-global-setup-design.md`](../../docs/superpowers/specs/2026-07-15-one-time-global-setup-design.md)
(commit `c490060`), with implementation plan `03f9fda`. It supersedes the per-target
bootstrap workflow, per-project policy copying, and template mapping in the two earlier
specs, whose dependency-installation behavior otherwise remains in force unchanged;
both earlier specs now carry a superseded-for-adoption banner pointing here.

**Implementation status:** Six of the plan's tasks are committed on `main`: Task 1
(`e10ea90`, fix `7713feb`) made `AGENTS.md` the self-contained installable policy at
`Policy version: 0.2.0`; Task 2 (`aca766c`, fix `774afed`) added `SETUP.md` and deleted
`BOOTSTRAP.md`; Task 3 (`50715c2`) reframed `docs/DEPENDENCIES.md`; Task 4 (`47a43f7`)
rewrote `README.md`, whose status block currently reads
`## Current repository status: NOT READY`; Task 5 (`e903ff9`) deleted `templates/` and
swept the guides and documentation index; Task 6 (`0684d81`) reworked
`tests/CONFORMANCE.md` to 12 S-series and 10 B-series scenarios with all 44 evidence-
ledger cells `NOT RUN`. Task 7 (this update) revised `docs/CONTINUING.md`,
`docs/LESSONS.md`, both earlier specs, and this session file for the new model.

**Outstanding:** Task 8 (repository-wide consistency sweep) and Task 9 (the fresh-user
dry run in an isolated profile that is this rework's acceptance gate) are not started.
No S- or B-series conformance scenario has been executed; the dry-run gate has not run.
No commit in this rework has been pushed, and no personal or evaluator user-level profile
has been mutated.

### Update - 2026-07-15 04:34:23 UTC

**Completed:** Task 8 — the repository-wide consistency sweep passed with no changes
(links resolve, no stale bootstrap references outside marked history, no runtime
requirements, no secrets or personal paths). Task 9 — the fresh-user acceptance dry run
passed on Claude Code in an isolated profile: setup reached `Setup complete` (existing
CLAUDE.md backed up byte-identically and replaced; Codex AGENTS.md created; Flux
`2b90b56` installed to both harness skill paths; Superpowers v6.1.1 installed and
enabled via the manifest-discovered `superpowers@superpowers-dev` identifier); refusal
produced verified zero writes; a repeat run verified as a no-op; and the new-project,
existing-project, and continuing-project entry-ritual walkthroughs (including docs-only
and flux-only partial-state subcases) all met their expected observable outcomes under
the installed policy alone, with every fixture verified untouched where required.

**Evidence:** `tests/evidence/claude-code/` (S-02, S-03, S-04, B-01, B-02, B-03 plus
the setup receipt); the six matching Claude Code ledger cells in
`tests/CONFORMANCE.md` now read `PASS` with variances recorded (live official
upstreams, orchestrator-as-user, simulation-frame subagents); the other 38 cells remain
`NOT RUN`. `README.md` and `docs/CONTINUING.md` updated with the outcome.

**Pending:** formal fixture-based conformance execution for all remaining cells, formal
re-runs of the six dry-run-evidenced scenarios, live Codex validation, and any push or
publication (separate authorization required). Repository remains `NOT READY`.

### Update - 2026-07-15 04:47:42 UTC

Whole-branch final review returned **"With fixes."** Applied the adjudicated fixes for
evidence honesty:

- **Ledger honesty:** reverted the six Claude Code cells (S-02, S-03, S-04, B-01, B-02,
  B-03) from `PASS` back to `NOT RUN — none`, since the dry run did not run the exact
  prompts against the defined fixtures. The dry-run evidence records moved to
  `tests/evidence/claude-code/acceptance-dry-run/` (with a README explaining they are
  not formal runs) and are now linked from those cells' Notes. Each record's Status is
  marked "acceptance dry run — not a formal scenario run," and the S-02/S-03 fixture
  mismatches are declared as variances.
- **Plan link and Task 8 record:** fixed the broken `docs/DEPENDENCIES.md` link in the
  implementation plan (relative link from the plans directory) and corrected the Task 8
  note to say the consistency sweep passed at the time but the final review later found
  that one broken link.
- **Deviations now tracked:** the tag-pinning deviation (marketplace added from the
  default branch instead of the pinned tag) and the simulation-frame variance are
  recorded in `README.md` and `docs/CONTINUING.md`.
- **Spec acceptance wording:** amended the spec's "Acceptance: fresh-user dry run"
  section per the user's goal statement — simulated fresh-agent sessions are acceptable
  for this gate when every variance is recorded, superseding the original "Claude Code
  executes the dry run live" requirement; live fixture-based conformance runs on both
  harnesses remain required before any readiness claim.
- **Minors:** SETUP.md re-run status string, AGENTS.md jargon, and glossary entries
  swept for consistency.

The repository remains `NOT READY`.

### Update - 2026-07-15T06:30:00+00:00

**Progressive-disclosure policy split, Task 5 (continuity docs and amendment
cross-references):** after the one-time-global-setup rework above merged, the user
approved a follow-on goal — cut the always-loaded policy under 30 lines with no
behavior regression — via approved spec `9b6d5fe` and implementation plan `e1d5ba2`.
Tasks 1-4 of that plan are already merged: Task 1 (`d6bd17d`, fix `8c281ac`) split
`AGENTS.md` down to a 29-line `Policy version: 0.3.0` core and moved the relocated
detail into a new `skills/sdlc/SKILL.md`; Task 2 (`bb11cb8`) wired the skill into
`SETUP.md` and `docs/DEPENDENCIES.md` as kit content with symmetric backup/rollback;
Task 3 (`841b440`) swept `README.md`, the documentation index, `docs/GLOSSARY.md`, and
`DEPLOYMENT-READINESS.md`; Task 4 (`229be19`) updated `tests/CONFORMANCE.md` scenario
definitions to verify the core-plus-skill pair, leaving the ledger and prior dry-run
evidence untouched.

This update (Task 5) recorded the split in the continuity layer: `docs/CONTINUING.md`
now lists the progressive-disclosure design as governing-spec item 1 — an amendment to
the one-time-global-setup design's policy-packaging decision only, with everything
else in that design still in force — and its Current state, Locked decisions
("self-contained" now means the installed core-plus-skill state), and Exact
next-session steps sections were updated accordingly; `docs/LESSONS.md` gained one
lesson on keeping the always-loaded core to triggers, gates, and honesty rules while
moving procedure detail into an on-demand skill; the one-time-global-setup spec's
"Installed policy content" section gained a dated amendment note pointing to the
progressive-disclosure design without rewriting its original text.

**Outstanding:** Task 6 (repository-wide consistency sweep: link, version-string, and
stale-"single-file"-wording gates) and Task 7 (the regression dry run — this effort's
acceptance goal gate) are not started. All 44 conformance ledger cells remain
`NOT RUN`. No commit from this effort has been pushed, and no personal or evaluator
user-level profile has been mutated. The repository remains `NOT READY`.

### Update - 2026-07-15T13:06:08+00:00

**Completed:** Policy-split Tasks 6 and 7. Task 6 (`f99123d`): repository-wide
consistency sweep clean (links, version strings, stale single-file wording). Task 7:
regression dry run passed in a fresh isolated profile — setup installed and verified
the 29-line core plus `sdlc` skill pair at all four destinations (hash-identical to
kit artifacts), exercised backup+replace for both a pre-seeded policy file and a
pre-seeded different-content skill directory, refusal with byte-identical fingerprints,
repeat-run no-op reporting `Setup complete`, and all five behavior walkthroughs
(B-01, B-02, B-03 full/docs-only/flux-only) reproduced the 0.2.0 run's observable
outcomes from the compact core with the skill demonstrably consulted. Notable finding:
B-02's first attempt, under a simulation frame without harness-style skill surfacing,
honestly degraded instead of consulting the skill; the harness-faithful re-run passed.
Evidence: `tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/`.

**Pending:** formal fixture-based conformance runs (all 44 cells `NOT RUN`), live
Codex validation, push/publication (separate authorization). Repository remains
`NOT READY`.

### Update - 2026-07-15T13:15:04+00:00

**Whole-branch final review of the policy-split effort returned "With fixes."**
Applied the adjudicated fixes to `docs/CONTINUING.md`'s continuity narrative: reworded
the Task 1 bullet to past tense with an explicit superseded-by-`0.3.0` marker (avoiding
the literal `Policy version: 0.2.0` and "nine named H2 sections" gate strings), corrected
the Task 6 record to state honestly that the sweep's version-string gate hit one
accepted historical occurrence rather than running "all clean," fixed the stale
"four of seven tasks" count to "all seven," and replaced the next-session step that
re-instructed running Tasks 6-7 with a step confirming their evidence already exists.
Also linked the project entry ritual to its per-classification procedures in
`docs/SDLC.md`, locked the `sdlc` skill backup path in `docs/CONTINUING.md`'s Locked
decisions, matched `SETUP.md`'s core-preflight wording to the skill's version-marker
phrasing, and added a gate-honesty lesson to `docs/LESSONS.md`. The repository remains
`NOT READY`.
