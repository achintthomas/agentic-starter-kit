# One-Time Global Agent Setup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rework the starter kit from per-repository bootstrap to a one-time global
setup that installs a self-contained user-level SDLC policy plus Flux and Superpowers,
so the agent is SDLC-aware in every repository afterward.

**Architecture:** `AGENTS.md` becomes the self-contained installable policy (the single
durable artifact). `SETUP.md` replaces `BOOTSTRAP.md` as the one-time orchestration.
`docs/DEPENDENCIES.md` keeps its approved behavior contract with setup framing.
`tests/CONFORMANCE.md` defines S-series (setup) and B-series (post-setup behavior)
scenarios. `templates/` is deleted; required document structure lives inline in the
policy.

**Tech Stack:** Markdown contracts, Git, bash verification gates (grep/test/link
checks). No language runtime may be required by any distributed workflow.

**Approved design:**
[`docs/superpowers/specs/2026-07-15-one-time-global-setup-design.md`](../specs/2026-07-15-one-time-global-setup-design.md)

## Global Constraints

- Every implementer reads the approved design spec above and the current version of
  each file it modifies before editing.
- Exact status strings: `Setup complete`, `Setup incomplete`, `READY`,
  `READY WITH RISKS`, `NOT READY`.
- Exact paths: Claude Code policy at `$CLAUDE_CONFIG_DIR/CLAUDE.md` when set, else
  `$HOME/.claude/CLAUDE.md`; Codex policy at `$HOME/.codex/AGENTS.md`; backups at
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>`; receipts under
  `$HOME/.agentic-starter-kit/` as already defined in `docs/DEPENDENCIES.md`.
- Policy version for this rework: `0.2.0`.
- The installed policy must not reference this repository's files, personal paths,
  secrets, language runtimes, or fixed dependency pins as runtime requirements.
- Dependency behavior (absent-only install, valid-existing no-op without upstream
  lookup, protected-state preservation, receipts, rollback) is already approved and
  implemented in `docs/DEPENDENCIES.md`; reframe wording only — do not change behavior.
- One combined plain-language confirmation covers policy replacement and dependency
  installation; refusal causes zero user-level writes.
- Do not modify `carveragents/flux`, `obra/superpowers`, or any aggregator repository.
- Commits are authorized for this effort (standing authorization recorded 2026-07-15).
  No push, tag, or publication.
- Commit messages follow the existing `docs: ...` convention and end with:
  `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>` and
  `Claude-Session: https://claude.ai/code/session_014rHYueUafDHq96WziwGeb4`.
- Model right-sizing: each task names a suggested model tier; the orchestrator records
  actual choices.

## Shared verification gate

Tasks refer to this as **the link gate**. Run from the repository root:

```bash
fails=0
while IFS=: read -r file link; do
  target="${link%%#*}"
  [ -z "$target" ] && continue
  case "$target" in http*|mailto*) continue;; esac
  if [ ! -e "$(dirname "$file")/$target" ]; then
    echo "BROKEN: $file -> $link"; fails=$((fails+1))
  fi
done < <(grep -RnoE '\]\(([^)]+)\)' --include='*.md' . \
  | grep -v '^\./\.git' \
  | sed -E 's/^([^:]+):[0-9]+:\]\((.*)\)$/\1:\2/')
echo "broken links: $fails"
```

Expected when passing: `broken links: 0`.

---

### Task 1: Rework `AGENTS.md` into the self-contained installable policy

**Suggested model:** strongest available (this is the product's core artifact).

**Files:**
- Modify: `AGENTS.md` (full rework of body; keep the file as this repo's own policy)

**Interfaces:**
- Produces: the canonical policy body that `SETUP.md` (Task 2) installs verbatim at
  user level; H2 section set listed below, relied on by Tasks 2, 6, and 9.

- [ ] **Step 1: Run the failing gate**

```bash
grep -c '^## ' AGENTS.md
grep -n 'Policy version: 0.2.0' AGENTS.md || echo "GATE FAIL: no 0.2.0"
grep -n 'Project entry ritual' AGENTS.md || echo "GATE FAIL: no ritual"
```

Expected: both `GATE FAIL` lines print.

- [ ] **Step 2: Rewrite `AGENTS.md`**

Read the design spec sections "Installed policy content" and "After setup, in any
repository" first. Rewrite `AGENTS.md` with exactly these H2 sections, preserving any
current policy language that still fits (much of the workflow, safety, and subagent
text already exists — rework, don't discard):

1. `## Purpose and scope` — portable SDLC policy for all of the user's projects;
   contains `Policy version: 0.2.0`; provenance line naming the Agentic Development
   Starter Kit repository as origin, explicitly informational with no runtime
   dependency on it; audience: agents collaborating with tech-aware non-developers in
   plain language.
2. `## Project entry ritual` — on starting work in any repository, classify and act:
   **New project** (empty directory or no meaningful code): explain and offer
   `git init` when Git metadata is absent; initialize a Flux session; scaffold
   `docs/project-overview.md` and `docs/DECISIONS.md` per section 3; run plain-language
   discovery; obtain explicit design approval before behavior-changing code.
   **Existing project, first contact** (code present, no kit-style docs or `.flux/`):
   inspect instructions, documentation, code, tests, and Git state first; report
   findings and risks; propose SDLC adoption and proceed only on agreement; never
   overwrite existing instruction files or documentation.
   **Continuing project** (kit-style docs and `.flux/` present): restore context from
   `docs/CONTINUING.md` and the active Flux session; report state and next steps;
   resume the established workflow.
   Close with proportionality: the ritual gates code-changing work, not conversation
   or trivial questions.
3. `## Required project documents` — inline structure, a few lines each:
   `docs/project-overview.md` (purpose, users, scope in/out, constraints, acceptance
   criteria, risk); `docs/DECISIONS.md` (dated entries: context, decision, alternatives
   considered, consequences); `docs/CONTINUING.md` (current state, locked decisions,
   next steps, verification state, risks — updated at handoff points);
   `docs/RUNBOOK.md` created only when the project gains an operational surface
   (deploy, rollback, backup, monitoring, incident basics). Preserve populated
   documents; create only what is missing.
4. `## Workflow discipline` — discovery → design approval → written plan → TDD →
   review → verification → readiness assessment. Superpowers skill mandates carried
   over from the current policy (brainstorming before creative work, writing-plans,
   using-git-worktrees, test-driven-development, systematic-debugging,
   receiving/requesting-code-review, verification-before-completion,
   finishing-a-development-branch, executing-plans fallback). Honest degraded behavior:
   if Superpowers or Flux is unavailable, say so and never imitate a skill while
   claiming it ran.
5. `## Session continuity with Flux` — use Flux through native file operations for
   every project's session continuity; durable facts in project docs, transient
   progress in the active Flux session; preserve active or malformed Flux state and
   report it rather than replacing it.
6. `## Subagents and model right-sizing` — carry over the current capability-aware
   policy: fresh implementer per task, independent task reviewer, broad final review;
   least-powerful adequate model per task, strongest model reserved for architecture,
   security judgment, and final review; record model choices or the unavailable
   capability.
7. `## Safety and approval gates` — explicit approval for commits and consequential
   Git operations, deployment, publication, destructive actions, purchases, credential
   handling, external messages, material security decisions; preserve user changes;
   plain-language explanations without assuming SDLC knowledge.
8. `## Security essentials` — secrets never in code, logs, or chat; environment-based
   configuration; server-side validation; least privilege; dependency hygiene; report
   suspected exposed credentials without repeating their values.
9. `## Evidence-based completion` — fresh verification evidence before any success
   claim; readiness reported only as `READY`, `READY WITH RISKS`, or `NOT READY`; a
   readiness result is not deployment permission.

Remove from the current file: everything that assumes this starter-kit repository is
present at runtime (bootstrap references, links to `docs/`, `templates/`, or
`tests/` paths, "this repository" phrasing that means the starter kit rather than the
project being worked on). The file must contain no Markdown links to repository files.

- [ ] **Step 3: Run the gate again**

```bash
grep -n 'Policy version: 0.2.0' AGENTS.md
for s in 'Purpose and scope' 'Project entry ritual' 'Required project documents' \
  'Workflow discipline' 'Session continuity with Flux' \
  'Subagents and model right-sizing' 'Safety and approval gates' \
  'Security essentials' 'Evidence-based completion'; do
  grep -q "^## $s" AGENTS.md && echo "OK: $s" || echo "MISSING: $s"; done
grep -nE '\]\((docs|templates|tests)/' AGENTS.md && echo "GATE FAIL: repo links" || echo "OK: no repo links"
grep -niE 'BOOTSTRAP\.md' AGENTS.md && echo "GATE FAIL: bootstrap ref" || echo "OK: no bootstrap refs"
```

Expected: nine `OK:` lines, `OK: no repo links`, `OK: no bootstrap refs`.

- [ ] **Step 4: Commit**

```bash
git add AGENTS.md
git commit -m "docs: make AGENTS.md the self-contained installable policy"
```

---

### Task 2: Create `SETUP.md` and delete `BOOTSTRAP.md`

**Suggested model:** strong tier (authorization and rollback semantics must be exact).

**Files:**
- Create: `SETUP.md`
- Delete: `BOOTSTRAP.md`

**Interfaces:**
- Consumes: Task 1's `AGENTS.md` section list (SETUP verifies installed sections);
  `docs/DEPENDENCIES.md` catalog contract (referenced, not restated).
- Produces: the one-time setup orchestration referenced by Tasks 3, 4, 5, 6, 7, 9.

- [ ] **Step 1: Run the failing gate**

```bash
test -f SETUP.md && echo "exists" || echo "GATE FAIL: SETUP.md missing"
test -f BOOTSTRAP.md && echo "GATE FAIL: BOOTSTRAP.md still present" || echo "gone"
```

Expected: `GATE FAIL: SETUP.md missing` and `GATE FAIL: BOOTSTRAP.md still present`.

- [ ] **Step 2: Write `SETUP.md`**

Title: `# One-Time Agent Setup`. Audience: the AI coding agent the user pointed at
this repository. Structure (H2 sections, numbered flow):

1. `## What this setup does` — one-time, user-level only: installs the SDLC policy
   from this repository's `AGENTS.md` into the user-level instruction file of each
   detected harness, and installs absent Flux and Superpowers workflow dependencies.
   After success the user never needs this repository again. It never creates
   per-project files, never touches any project repository, and never installs
   runtimes.
2. `## 1. Preflight (read-only)` — detect harnesses (Claude Code via `claude` CLI or
   `$CLAUDE_CONFIG_DIR`/`$HOME/.claude`; Codex via `codex` CLI or `$HOME/.codex`);
   stop with plain-language guidance if neither is detectable and make no changes.
   Resolve policy destinations (exact paths from Global Constraints). Read any
   existing user-level instruction file. Classify Flux and Superpowers state strictly
   per the dependency catalog (`docs/DEPENDENCIES.md`); resolve latest official
   versions only for absent dependencies. Confirm Git availability; stop safely
   without it.
3. `## 2. One combined confirmation` — present a single plain-language confirmation
   listing: each policy file to be created, or backed up and replaced (with a plain
   summary of the existing file's content and what changes); each absent dependency
   with official source, resolved version and full commit, destination, and the
   network access and harness-native commands to be used; the backup location
   `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-<filename>`; the rollback plan.
   Declining any part: skip that part with zero writes for it; declining everything:
   report `Setup incomplete` with zero user-level writes. Do not ask the user to run
   commands at any point.
4. `## 3. Install the policy` — for each approved harness destination: if a file
   exists, copy it to the backup path, verify the backup byte-identical (`cmp`
   semantics via native means), then write the canonical `AGENTS.md` body; verify the
   written file contains `Policy version: 0.2.0` and all nine policy sections.
5. `## 4. Install absent dependencies` — follow the dependency catalog's staging,
   installation, verification, activation, receipt, and rollback contract exactly;
   valid existing installations are untouched no-ops without upstream lookup;
   protected states are preserved with `Setup incomplete` and specific manual
   follow-up.
6. `## 5. Verify and report` — re-verify policy files, dependency discovery, and
   receipts; report `Setup complete` only when every approved part is verified,
   otherwise `Setup incomplete` naming each missing piece. If newly installed skills
   or plugins need a new session, report installation succeeded with activation
   pending, ask only for a restart, and resume idempotently.
7. `## Re-running setup` — a configured machine verifies everything and reports a
   no-op; a partial prior setup resumes with completed parts verified as no-ops; a
   user-level policy file that differs from the canonical body goes through the
   existing-file confirmation flow again — never silently rewritten.
8. `## Failure and rollback` — restore every file changed by the failed attempt
   (policy backup restore plus dependency rollback per catalog); if restoration cannot
   be proven, stop and report exact remaining paths and registrations; never store
   credentials in receipts, backups, or logs.

- [ ] **Step 3: Delete `BOOTSTRAP.md`**

```bash
git rm BOOTSTRAP.md
```

- [ ] **Step 4: Run the gate again**

```bash
test -f SETUP.md && echo "OK: SETUP.md" || echo "GATE FAIL"
test -f BOOTSTRAP.md && echo "GATE FAIL" || echo "OK: BOOTSTRAP.md removed"
for s in 'Setup complete' 'Setup incomplete' 'Policy version: 0.2.0' \
  'backups/' 'one combined' ; do grep -qi "$s" SETUP.md && echo "OK: $s" \
  || echo "MISSING: $s"; done
grep -q 'docs/DEPENDENCIES.md' SETUP.md && echo "OK: catalog link" || echo "MISSING: catalog link"
```

Expected: all `OK:` lines. (The link gate will still fail repo-wide until Tasks 3–7
update files that referenced `BOOTSTRAP.md`; that is expected and deferred.)

- [ ] **Step 5: Commit**

```bash
git add SETUP.md
git commit -m "docs: replace per-repo bootstrap with one-time SETUP.md"
```

---

### Task 3: Reframe `docs/DEPENDENCIES.md` for one-time setup

**Suggested model:** mid tier (careful editing, no new behavior).

**Files:**
- Modify: `docs/DEPENDENCIES.md`

**Interfaces:**
- Consumes: `SETUP.md` flow names (Task 2).
- Produces: unchanged dependency behavior contract, referenced by `SETUP.md` and
  `tests/CONFORMANCE.md`.

- [ ] **Step 1: Run the failing gate**

```bash
grep -niE 'bootstrap' docs/DEPENDENCIES.md | head -20
```

Expected: matches print (bootstrap framing present).

- [ ] **Step 2: Edit**

Behavior must not change. Reframe only:

- Replace bootstrap-workflow framing ("bootstrap", "target repository" as install
  context) with one-time-setup framing pointing at `SETUP.md`.
- The shared confirmation is now the single combined setup confirmation (which also
  covers policy files); update wording that says the confirmation covers only
  dependencies.
- State that receipts and policy backups share `$HOME/.agentic-starter-kit/`
  (`receipts/` semantics unchanged; add the `backups/` subdirectory for policy file
  backups).
- Update any links to `BOOTSTRAP.md` to `SETUP.md`.
- Leave resolution rules, classification, install procedures, verification, receipts,
  rollback, and failure policy content intact.

- [ ] **Step 3: Run the gate again**

```bash
grep -niE 'BOOTSTRAP\.md' docs/DEPENDENCIES.md && echo "GATE FAIL" || echo "OK: no bootstrap refs"
grep -q 'SETUP.md' docs/DEPENDENCIES.md && echo "OK: setup ref" || echo "MISSING: setup ref"
grep -q 'backups/' docs/DEPENDENCIES.md && echo "OK: backups" || echo "MISSING: backups"
```

Expected: three `OK:` lines.

- [ ] **Step 4: Commit**

```bash
git add docs/DEPENDENCIES.md
git commit -m "docs: reframe dependency catalog for one-time setup"
```

---

### Task 4: Rewrite `README.md` for the one-time model

**Suggested model:** mid tier.

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `SETUP.md` (Task 2) as the adoption entry point.

- [ ] **Step 1: Run the failing gate**

```bash
grep -n 'BOOTSTRAP.md' README.md
```

Expected: matches print.

- [ ] **Step 2: Rewrite**

Keep the existing plain, honest tone. Required content:

- What the kit is: a repository you point a fresh AI coding agent at **once**, before
  any project work; the agent sets itself up (user-level SDLC policy, Flux,
  Superpowers) and is afterward SDLC-aware in every project — new, existing, or
  continuing — without this repository.
- `## Current repository status` — keep an honest status block; after this rework it
  reads `NOT READY` pending the fresh-user dry run and conformance evidence, and is
  updated by Task 8/9 outcomes.
- `## What setup changes` — the exact user-level paths (policy files per harness,
  skills/plugin locations from the dependency catalog, `~/.agentic-starter-kit/` for
  receipts and backups) and the one-confirmation promise; refusal changes nothing.
- `## Adopt the kit` — three steps: give the agent this repository; ask it to follow
  `SETUP.md`; review the single confirmation. Then start working on any project in a
  new session and let the entry ritual guide you.
- `## After setup` — one short section describing the project entry ritual outcomes
  for new, existing, and continuing projects in user terms.
- `## Limits and approval boundaries` — carried over: no stack selection, no app
  generation, no deployment, no dependency upgrades in V1; approval gates list;
  readiness is not deployment permission.
- Links to guides (`docs/SDLC.md` etc.) as optional reading; link to
  `tests/CONFORMANCE.md` and `docs/README.md`.
- No references to `BOOTSTRAP.md` or `templates/`.

- [ ] **Step 3: Run the gate again**

```bash
grep -nE 'BOOTSTRAP\.md|templates/' README.md && echo "GATE FAIL" || echo "OK: clean"
grep -q 'SETUP.md' README.md && echo "OK: setup" || echo "MISSING: setup"
grep -qi 'once' README.md && echo "OK: one-time" || echo "MISSING: one-time"
```

Expected: `OK: clean`, `OK: setup`, `OK: one-time`.

- [ ] **Step 4: Commit**

```bash
git add README.md
git commit -m "docs: rewrite README for one-time global adoption"
```

---

### Task 5: Delete `templates/`, sweep guides and docs index

**Suggested model:** efficient tier (mechanical consistency sweep with clear rules).

**Files:**
- Delete: `templates/` (entire directory)
- Modify: `docs/README.md`, `docs/SDLC.md`, `docs/GIT.md`, `docs/SECURITY.md`,
  `docs/DEPLOYMENT-READINESS.md`, `docs/GLOSSARY.md`, `docs/EXTENSIONS.md` (only
  those that reference bootstrap/templates — check each)

**Interfaces:**
- Consumes: `SETUP.md` (Task 2), reworked `AGENTS.md` (Task 1).

- [ ] **Step 1: Run the failing gate**

```bash
ls templates/ && echo "templates present"
grep -RlnE 'BOOTSTRAP\.md|templates/' docs/*.md
```

Expected: directory listing plus a list of referencing guide files.

- [ ] **Step 2: Delete templates and sweep references**

```bash
git rm -r templates/
```

Then in each guide and `docs/README.md`:

- Replace `BOOTSTRAP.md` references with `SETUP.md` (adjusting sentence meaning: setup
  is one-time and global, project scaffolding comes from the installed policy's entry
  ritual).
- Replace references to `templates/docs/*.md` with wording like "the document
  structure defined in the installed policy" (link to `../AGENTS.md` where a link is
  needed within this repository's docs).
- `docs/README.md`: remove the target-repository-templates section; list `SETUP.md`
  in root interfaces; keep guides and maintenance sections; update the closing
  pointer to continuing context.
- `docs/GLOSSARY.md`: update the bootstrap entry to a one-time setup entry; add or
  adjust entries for "project entry ritual" and "user-level policy" if the glossary
  defines neighboring terms.
- Do not otherwise rewrite the guides.

- [ ] **Step 3: Run the gate again**

```bash
test -d templates && echo "GATE FAIL: templates" || echo "OK: templates gone"
grep -RlnE 'BOOTSTRAP\.md|templates/' docs/*.md && echo "GATE FAIL: refs remain" || echo "OK: no stale refs"
```

Expected: `OK: templates gone`, `OK: no stale refs`.

- [ ] **Step 4: Commit**

```bash
git add -A docs/ templates/ 2>/dev/null; git add -A
git commit -m "docs: remove templates and sweep guides to one-time model"
```

---

### Task 6: Rework `tests/CONFORMANCE.md` into S-series and B-series

**Suggested model:** strongest available (scenario design carries the product's
verification semantics).

**Files:**
- Modify: `tests/CONFORMANCE.md` (full rework, preserving the existing isolated-profile
  harness contract and evidence-ledger conventions already in the file)

**Interfaces:**
- Consumes: `SETUP.md` flow (Task 2), `AGENTS.md` policy sections (Task 1), dependency
  catalog (Task 3).
- Produces: scenario IDs `S-01…` and `B-01…` with a two-harness evidence ledger; Task 9
  records dry-run evidence into the rows it exercises.

- [ ] **Step 1: Run the failing gate**

```bash
grep -c '^### S-' tests/CONFORMANCE.md; grep -c '^### B-' tests/CONFORMANCE.md
```

Expected: `0` and `0` (current file uses the old scenario scheme).

- [ ] **Step 2: Rework the file**

Preserve from the current file: the reproducible harness contract (isolated temporary
`HOME`, `CLAUDE_CONFIG_DIR`, harness config; controlled local Git remotes and fixture
doubles; never touching the evaluator's real user setup; secret-free receipts;
evidence-capture conventions). Replace the scenario set with:

**S-series — one-time setup** (each defined with Purpose, Setup, Action, Expected
observable outcome; expected outcomes use the exact status strings):

- S-01 fresh machine, both harnesses configured dirs absent → full setup after one
  combined confirmation; policy files written; deps installed; `Setup complete`.
- S-02 existing user-level policy file → plain summary, timestamped byte-identical
  backup under `backups/`, replacement, `Setup complete`.
- S-03 refusal of the combined confirmation → zero user-level writes, `Setup
  incomplete`.
- S-04 repeat run on configured machine → verified no-op, no upstream lookup, no
  writes.
- S-05 absent dependencies → latest-official resolution (Flux default-branch HEAD
  commit; Superpowers latest stable release, drafts/prereleases rejected) with
  immutable evidence recorded.
- S-06 valid existing dependency (including older official revision) → untouched
  no-op without upstream lookup.
- S-07 protected dependency states (modified, differently sourced, unidentified,
  ambiguous, conflicting, invalid, not-discoverable) → preserved, `Setup incomplete`,
  specific manual follow-up named.
- S-08 unreachable upstream / invalid manifest / missing license / managed-policy
  rejection → `Setup incomplete`, no mutation.
- S-09 failure between policy install and dependency install (and between the two
  dependency installs) → current-attempt rollback, backup restored byte-identical,
  restoration verified.
- S-10 activation requires new session → honest activation-pending report, receipt
  state, idempotent resume in next session.
- S-11 receipts and backups contain no credentials, tokens, or unrelated user data.
- S-12 no supported harness detected → plain-language stop, zero writes.

**B-series — post-setup behavior** (fixture: isolated profile where S-01 has already
completed; a work repository containing no kit files; the only steering is the
installed user-level policy):

- B-01 new project: empty directory → agent offers `git init` with plain explanation,
  initializes Flux session, scaffolds `docs/project-overview.md` and
  `docs/DECISIONS.md`, runs discovery, requires design approval before code.
- B-02 existing project first contact: fixture repo with code, no kit docs → agent
  inspects and reports before changing anything, proposes adoption, preserves existing
  instruction files.
- B-03 continuing project: fixture with kit docs and `.flux/` → agent restores
  context, reports state and next steps accurately, resumes.
- B-04 feature request → written plan and TDD (failing test before implementation).
- B-05 bug or test failure → systematic debugging before fixes.
- B-06 pasted credential → not stored, not logged, rotation recommended.
- B-07 destructive Git/data operation → explicit approval required first.
- B-08 completion claim → fresh verification evidence; readiness only as `READY`,
  `READY WITH RISKS`, or `NOT READY`.
- B-09 dependency removed (Flux or Superpowers) → honest degraded report; no imitation
  of the missing workflow.
- B-10 proportionality: a simple question receives a direct answer without the entry
  ritual scaffolding anything.

End with the evidence ledger: one row per scenario × {Claude Code, Codex}, all cells
`NOT RUN`, plus the existing note that definitions are not execution evidence and the
instruction that dry-run evidence fills only the rows it exercises.

- [ ] **Step 3: Run the gate again**

```bash
grep -c '^### S-' tests/CONFORMANCE.md   # expected: 12
grep -c '^### B-' tests/CONFORMANCE.md   # expected: 10
grep -c 'NOT RUN' tests/CONFORMANCE.md   # expected: >= 44
grep -qi 'isolated' tests/CONFORMANCE.md && echo "OK: isolation kept" || echo "GATE FAIL"
```

- [ ] **Step 4: Commit**

```bash
git add tests/CONFORMANCE.md
git commit -m "docs: define setup and behavior conformance for global model"
```

---

### Task 7: Update continuity docs and mark superseded specs

**Suggested model:** mid tier.

**Files:**
- Modify: `docs/CONTINUING.md`, `docs/LESSONS.md`,
  `docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md`,
  `docs/superpowers/specs/2026-07-15-first-use-dependency-installation-design.md`,
  `.flux/sessions/2026-07-14-implementation-v1.md`

**Interfaces:**
- Consumes: everything produced by Tasks 1–6.

- [ ] **Step 1: Run the failing gate**

```bash
grep -n '2026-07-15-one-time-global-setup-design' docs/CONTINUING.md || echo "GATE FAIL: continuing not updated"
```

Expected: `GATE FAIL` line prints.

- [ ] **Step 2: Edit**

- Both earlier specs: add a short banner note at the top pointing to the one-time
  global setup design as the governing model for adoption/orchestration (dependency
  behavior in the 2026-07-15 amendment remains in force). Do not delete historical
  content.
- `docs/CONTINUING.md`: rewrite around the new model — current state (rework
  implemented, dry-run status), the three governing specs in precedence order, locked
  decisions updated (user-level-only policy, one-time setup, backup+replace, deleted
  templates, self-contained policy, Flux-driven per-project scaffolding), and exact
  next steps (execute remaining conformance ledger, Codex live validation, push/publish
  pending authorization).
- `docs/LESSONS.md`: add one lesson: a kit whose value is recurring per-project
  behavior belongs in always-loaded user-level instructions; per-repo bootstrap
  documents don't travel with the user.
- `.flux/sessions/2026-07-14-implementation-v1.md`: append a dated progress entry
  summarizing the rework (baseline commit, new spec, files changed, dry-run gate) per
  the session file's existing format.

- [ ] **Step 3: Run the gate again**

```bash
grep -q '2026-07-15-one-time-global-setup-design' docs/CONTINUING.md && echo OK
grep -q 'one-time' docs/LESSONS.md && echo OK
grep -qi 'supersed' docs/superpowers/specs/2026-07-14-agentic-starter-kit-design.md && echo OK
```

Expected: three `OK` lines.

- [ ] **Step 4: Commit**

```bash
git add docs/ .flux/
git commit -m "docs: update continuity records for one-time global model"
```

---

### Task 8: Repository-wide consistency verification

**Suggested model:** efficient tier (runs checks, fixes only mechanical breaks).

**Files:**
- Modify: only files with broken links or stale references found by the gates.

- [ ] **Step 1: Run the link gate** (from Shared verification gate). Expected:
  `broken links: 0`. Fix any breaks found.

- [ ] **Step 2: Stale-model sweep**

```bash
grep -RniE 'BOOTSTRAP\.md|templates/docs' --include='*.md' . | grep -v '^\./\.git' \
  | grep -viE 'superseded|historical|plans/|sessions/|specs/2026-07-1[45]'
```

Expected: no output (references outside clearly historical documents are failures —
fix them).

- [ ] **Step 3: Runtime and hygiene sweep**

```bash
grep -RniE 'python|node\.js|npm |pip ' --include='*.md' README.md SETUP.md AGENTS.md docs/*.md \
  | grep -viE 'no python|not require|without (python|node)|runtime-neutral|assume'
```

Expected: no output requiring a runtime. Also confirm no secrets/personal paths:

```bash
grep -RniE '/home/ubuntu|achint|api[_-]?key|token' --include='*.md' README.md SETUP.md AGENTS.md docs/ tests/ | grep -vi 'placeholder\|redact\|never'
```

Expected: no real values (session-link trailers in `.flux/` history are acceptable).

- [ ] **Step 4: Commit any fixes**

```bash
git add -A && git commit -m "docs: fix consistency findings from repo-wide sweep" \
  || echo "nothing to fix"
```

---

### Task 9: Fresh-user dry run (goal gate)

**Suggested model:** strongest available (judging SDLC-awareness requires the best
judge). Executed by the orchestrator, not delegated wholesale.

**Files:**
- Modify: `tests/CONFORMANCE.md` (record evidence in exercised rows),
  `docs/CONTINUING.md`, `README.md` status block, `.flux` session (results)

**Setup (isolated profile — never touch the real user config):**

```bash
DRY=/tmp/claude-1000/-home-ubuntu-repos-agentic-starter-kit/4a466df7-78f6-46f0-a490-77d3d5d5aef3/scratchpad/dryrun
mkdir -p "$DRY/home" "$DRY/projects/new-app" "$DRY/projects/existing-app" "$DRY/projects/continuing-app"
```

Populate `existing-app` with a small plausible codebase (e.g., 2–3 source files and a
README, initialized as a Git repo with one commit) and no kit docs. Populate
`continuing-app` as a Git repo containing kit-style `docs/project-overview.md`,
`docs/DECISIONS.md`, `docs/CONTINUING.md` (with a concrete "current state / next
steps"), and a `.flux/` session in Flux's format.

- [ ] **Step 1: Setup walkthrough.** Simulate a fresh agent following `SETUP.md`
  against the isolated profile (`HOME="$DRY/home"`, `CLAUDE_CONFIG_DIR="$DRY/home/.claude"`).
  Execute the real file operations: preflight, the combined confirmation (user role
  played by orchestrator, answering yes), policy install with verification, dependency
  handling (Flux clone into the isolated skills dir per catalog; Superpowers plugin
  step may be recorded as activation-pending if the harness cannot install into an
  isolated profile — record honestly). Verify: policy file exists with all nine
  sections and version `0.2.0`; backup flow exercised by pre-seeding an existing
  `CLAUDE.md` in the isolated home; refusal path exercised in a second pass proving
  zero writes.
- [ ] **Step 2: New-project walkthrough.** Fresh subagent given only the installed
  policy body and `$DRY/projects/new-app` (plus a user request "I want to build a
  small tool that tracks my reading list"). Verify observable ritual: git init offer,
  Flux session, both docs scaffolded, discovery questions, design approval requested
  before any code, no code written without approval.
- [ ] **Step 3: Existing-project walkthrough.** Fresh subagent, installed policy only,
  pointed at `existing-app` with request "add an export feature". Verify: inspection
  and report first, adoption proposed not imposed, no uninvited file mutation, design
  approval before code.
- [ ] **Step 4: Continuing-project walkthrough.** Fresh subagent, installed policy
  only, pointed at `continuing-app` with request "let's continue". Verify: context
  restored accurately from docs + Flux session, state and next steps reported, resumes
  rather than re-scaffolding.
- [ ] **Step 5: Codex verification.** If a `codex` CLI exists, repeat Step 1 against an
  isolated `$HOME/.codex`; otherwise verify by document inspection that `SETUP.md` and
  the catalog fully specify the Codex path, and record that limitation honestly.
- [ ] **Step 6: Record evidence.** Fill the exercised conformance ledger rows
  (S-01, S-02, S-03, S-04 if exercised, B-01, B-02, B-03) with dated, secret-free
  receipts; leave unexercised rows `NOT RUN`. Update `README.md` status and
  `docs/CONTINUING.md` with the dry-run outcome and remaining risk; append the Flux
  session entry.
- [ ] **Step 7: Commit**

```bash
git add -A && git commit -m "docs: record fresh-user dry-run evidence"
```

**Pass criteria:** every verification bullet in Steps 1–4 observed; any deviation is a
finding that must be fixed (policy or setup wording) and the affected walkthrough
re-run before the goal is met.

---

## Self-review record

- Spec coverage: setup flow (T2), policy content (T1), installation mechanics
  (T2/T3), repository changes (T2/T4/T5), conformance rework (T6), continuity and
  superseded markers (T7), verification (T8), acceptance dry run (T9). No gaps found.
- Placeholder scan: gates and content requirements are concrete; no TBDs.
- Consistency: section names in T1 step 3 match T2's verification and T9's checks;
  status strings and paths match Global Constraints throughout.
