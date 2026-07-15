# Progressive-Disclosure Policy Split Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Split the installed policy into an under-30-line always-loaded core
(`AGENTS.md`) plus an installed `sdlc` personal skill carrying the full detail, with no
behavior regression.

**Architecture:** `AGENTS.md` keeps only the ritual trigger, hard gates, honesty rules,
and a pointer to the `sdlc` skill. New `skills/sdlc/SKILL.md` (kit content, installed
during the policy step of `SETUP.md`, same personal-skill mechanism as Flux) receives
the relocated 0.2.0 policy detail unchanged in behavior. Version bumps to
`Policy version: 0.3.0` in both artifacts so setup verifies them as a pair.

**Tech Stack:** Markdown contracts, Git, bash verification gates. No language runtime
may be required by any distributed workflow.

**Approved design:**
[`docs/superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md`](../specs/2026-07-15-progressive-disclosure-policy-design.md)

## Global Constraints

- Every implementer reads the approved design above and the current version of each
  file it modifies before editing. The 0.2.0 policy content to relocate is
  `git show 9b6d5fe:AGENTS.md`.
- **No behavior regression:** every element of the 0.2.0 policy must be traceable to
  the new core or the skill; nothing may be dropped or weakened.
- Version marker in BOTH core and skill: `Policy version: 0.3.0`.
- `AGENTS.md` total line count under 30 (`wc -l AGENTS.md` ≤ 29), no Markdown links,
  no repository paths, personal paths, secrets, runtime requirements, or pins.
- Skill destinations: Claude Code `$CLAUDE_CONFIG_DIR/skills/sdlc` when set, else
  `$HOME/.claude/skills/sdlc`; Codex `$HOME/.agents/skills/sdlc`. Skill backups:
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-sdlc/`.
- Exact status strings: `Setup complete`, `Setup incomplete`, `READY`,
  `READY WITH RISKS`, `NOT READY`.
- The `sdlc` skill is kit content installed in the policy step — never a third-party
  dependency; no upstream resolution; provenance is the recorded kit commit.
- Flux and Superpowers dependency behavior is unchanged.
- Commits are authorized for this effort (recorded 2026-07-15; the user instructed
  "Proceed" on this goal with the prior effort's commit-but-never-push pattern). No
  push, tag, or publication.
- Commit messages follow the `docs: ...` convention and end with:
  `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>` and
  `Claude-Session: https://claude.ai/code/session_014rHYueUafDHq96WziwGeb4`.

## Shared verification gate ("the link gate")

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
  | grep -v '^\./\.git\|^\./\.superpowers' \
  | sed -E 's/^([^:]+):[0-9]+:\]\((.*)\)$/\1:\2/')
echo "broken links: $fails"
```

Expected when passing: `broken links: 0`.

---

### Task 1: Author the `sdlc` skill and the under-30-line core

**Suggested model:** strongest available (the product's core artifacts; the
no-regression traceability lives here).

**Files:**
- Create: `skills/sdlc/SKILL.md`
- Modify: `AGENTS.md` (full rewrite to the core)

**Interfaces:**
- Produces: `AGENTS.md` core (< 30 lines, `Policy version: 0.3.0`, pointer to the
  `sdlc` skill) and `skills/sdlc/SKILL.md` (frontmatter `name: sdlc`, matching version
  marker). Tasks 2, 4, and 7 rely on both artifacts and the version string exactly.

- [ ] **Step 1: Run the failing gate**

```bash
test -f skills/sdlc/SKILL.md && echo "exists" || echo "GATE FAIL: skill missing"
lines=$(wc -l < AGENTS.md); [ "$lines" -le 29 ] && echo "core small" || echo "GATE FAIL: $lines lines"
grep -c 'Policy version: 0.3.0' AGENTS.md skills/sdlc/SKILL.md 2>/dev/null
```

Expected: both `GATE FAIL` lines print.

- [ ] **Step 2: Write `skills/sdlc/SKILL.md`**

Read `git show 9b6d5fe:AGENTS.md` (the 0.2.0 policy) and the design's "`sdlc` skill
content contract". Follow the personal-skill format of the Flux skill (YAML frontmatter
then Markdown). Frontmatter:

```yaml
---
name: sdlc
description: Use when starting or continuing any work in a code project or repository — defines the project entry ritual (new, existing, continuing), required project documents, the SDLC workflow and skill mandates, Flux session continuity, subagent and model selection, and security practices.
---
```

Body: relocate the 0.2.0 policy's content for spec items 1–6 (entry ritual with
partial-state rule; the four document structures; workflow discipline with the same
Superpowers skill list and degraded-honesty rule; Flux continuity; subagents and model
right-sizing; security essentials) **without behavioral change** — reorganize prose for
the skill format, do not weaken or drop obligations. Include the line
`Policy version: 0.3.0` near the top of the body. Do not duplicate the core's hard
gates verbatim as new obligations; where the detail expands on a core gate (e.g.,
design approval within the workflow sequence), reference it naturally. The skill must
not reference the starter-kit repository, contain Markdown links to repo files,
personal paths, secrets, runtime requirements, or pins.

- [ ] **Step 3: Rewrite `AGENTS.md` as the core**

Implement the design's "core content contract" exactly: identity + `Policy version:
0.3.0` + one-line informational provenance; the ritual trigger (classify new / existing
first contact / continuing with the fully-or-in-part partial rule; follow the `sdlc`
skill's ritual; plain questions just answered; ritual gates code-changing work); the
hard gates (design approval before behavior-changing code; explicit approval for
commits and consequential Git operations, deployment, publication, destructive actions,
purchases, credential handling, external messages, material security decisions; never
store, echo, or log secrets; preserve user changes; never overwrite existing
instructions or documentation uninvited); the honesty rules (fresh evidence before
success claims; `READY`/`READY WITH RISKS`/`NOT READY`; readiness is not deployment
permission; name unavailable workflows, never imitate them); the pointer ("Full
workflow, document structures, and subagent and model policy: read the `sdlc` skill
before starting the ritual."). Under 30 lines total including title and blanks.

- [ ] **Step 4: Run the gate again**

```bash
lines=$(wc -l < AGENTS.md); [ "$lines" -le 29 ] && echo "OK: $lines lines" || echo "GATE FAIL: $lines"
grep -c 'Policy version: 0.3.0' AGENTS.md          # expected: 1
grep -c 'Policy version: 0.3.0' skills/sdlc/SKILL.md  # expected: 1
grep -n 'name: sdlc' skills/sdlc/SKILL.md          # expected: frontmatter hit
grep -nE '\]\(' AGENTS.md skills/sdlc/SKILL.md && echo "GATE FAIL: links" || echo "OK: no links"
for s in 'sdlc' 'READY WITH RISKS' 'NOT READY' 'design approval' 'secrets'; do
  grep -qi "$s" AGENTS.md && echo "OK core: $s" || echo "MISSING core: $s"; done
for s in 'Project entry ritual\|entry ritual' 'project-overview' 'DECISIONS' 'CONTINUING' 'RUNBOOK' \
  'test-driven\|TDD' 'systematic-debugging' 'Flux' 'least-powerful\|least powerful' ; do
  grep -qiE "$s" skills/sdlc/SKILL.md && echo "OK skill: $s" || echo "MISSING skill: $s"; done
```

Expected: all `OK` lines, no `GATE FAIL`/`MISSING`.

- [ ] **Step 5: Traceability self-check**

Diff mentally against `git show 9b6d5fe:AGENTS.md` section by section; record in the
report a mapping table: each 0.2.0 H2 section → where its obligations now live (core,
skill, or both). Any obligation with no destination is a defect — fix before commit.

- [ ] **Step 6: Commit**

```bash
git add AGENTS.md skills/sdlc/SKILL.md
git commit -m "docs: split policy into compact core and sdlc skill"
```

---

### Task 2: Wire the skill into `SETUP.md` and the dependency catalog

**Suggested model:** strong tier (safety semantics).

**Files:**
- Modify: `SETUP.md` (sections: What this setup does; 1. Preflight; 2. One combined
  confirmation; 3. Install the policy; 5. Verify and report; Re-running setup; Failure
  and rollback)
- Modify: `docs/DEPENDENCIES.md` (only where it describes what setup touches/receipts)

**Interfaces:**
- Consumes: Task 1's artifacts and the version string `Policy version: 0.3.0`.
- Produces: setup contract for the skill used by Tasks 4 and 7. Skill verification =
  `SKILL.md` present at destination with `Policy version: 0.3.0` and frontmatter
  `name: sdlc`; core verification = version marker plus the core's required elements
  (ritual trigger, hard gates, honesty rules, sdlc pointer) rather than the old
  nine-section list.

- [ ] **Step 1: Run the failing gate**

```bash
grep -n 'skills/sdlc\|sdlc skill' SETUP.md || echo "GATE FAIL: setup lacks skill"
grep -n 'nine\|Purpose and scope' SETUP.md | head -3
```

Expected: `GATE FAIL` prints; old nine-section verification present.

- [ ] **Step 2: Edit `SETUP.md`**

- "What this setup does": the policy install now comprises the compact core into each
  harness's user-level instruction file **and** the `sdlc` skill into each harness's
  personal-skill location (exact destinations from Global Constraints).
- Preflight: read existing state at the skill destinations too; classification mirrors
  the policy file (existing content summarized; absent → create).
- Combined confirmation: list skill destinations and, for an existing skill directory,
  the backup location `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-sdlc/`.
- "3. Install the policy": for each approved harness — existing skill directory is
  copied to the backup path and verified identical (file-by-file compare) before
  replacement; then copy `skills/sdlc/` from the kit checkout; verify core (version
  `0.3.0` + required elements: ritual trigger, hard gates, honesty rules, `sdlc`
  pointer) and skill (`SKILL.md` present, frontmatter `name: sdlc`, `Policy version:
  0.3.0`). Replace the old nine-section verification wording.
- "5. Verify and report" and "Re-running setup": skill artifacts join the verified
  set; a valid existing core+skill pair at `0.3.0` re-verifies as a no-op reporting
  `Setup complete`.
- "Failure and rollback": restore a replaced skill directory from its backup; remove a
  newly created skill directory and verify the destination absent; existing wording
  pattern for the policy file applies symmetrically.

- [ ] **Step 3: Edit `docs/DEPENDENCIES.md`**

Only the framing that enumerates what setup writes/receipts: add the `sdlc` skill as
kit-content installed during the policy step (not a dependency; no upstream
resolution; provenance = recorded kit commit). Do not touch Flux/Superpowers behavior.

- [ ] **Step 4: Run the gate again**

```bash
grep -c 'skills/sdlc' SETUP.md            # expected: >= 3 (destinations + install + rollback)
grep -n 'nine' SETUP.md && echo "GATE FAIL: stale nine-section" || echo "OK"
grep -q 'backups/<UTC-timestamp>-sdlc/' SETUP.md && echo "OK: skill backup path" || echo "MISSING"
grep -q 'Policy version: 0.3.0' SETUP.md && echo "OK: 0.3.0" || echo "MISSING: 0.3.0"
grep -q 'sdlc' docs/DEPENDENCIES.md && echo "OK: catalog" || echo "MISSING: catalog"
```

Expected: all `OK`.

- [ ] **Step 5: Commit**

```bash
git add SETUP.md docs/DEPENDENCIES.md
git commit -m "docs: install sdlc skill alongside compact core in setup"
```

---

### Task 3: Sweep README, guides, and glossary

**Suggested model:** mid tier.

**Files:**
- Modify: `README.md`, `docs/README.md`, `docs/GLOSSARY.md`, and any guide referencing
  the policy's structure or version (check `docs/SDLC.md`, `docs/GIT.md`,
  `docs/SECURITY.md`, `docs/DEPLOYMENT-READINESS.md`, `docs/EXTENSIONS.md`,
  `CLAUDE.md`)

- [ ] **Step 1: Run the failing gate**

```bash
grep -RniE '0\.2\.0|nine (named )?(H2 )?sections' README.md docs/*.md CLAUDE.md | grep -v superpowers | head
grep -n 'sdlc skill' README.md || echo "GATE FAIL: README lacks skill"
```

Expected: stale hits print; `GATE FAIL` prints.

- [ ] **Step 2: Edit**

- `README.md` "What setup changes": add the `sdlc` skill install (destinations, backup
  path) beside the policy files; keep the one-confirmation promise wording; mention the
  compact-core + on-demand-skill shape in one plain sentence.
- `docs/README.md`: root-interfaces list gains `skills/sdlc/SKILL.md` ("full SDLC
  workflow detail installed at setup; the root `AGENTS.md` is the compact always-loaded
  core").
- `docs/GLOSSARY.md`: update "User-level policy" and "One-time setup" entries to
  mention the core + skill pair; keep other entries untouched.
- Guides: update only sentences that describe the policy as a single file or cite
  `0.2.0`/nine sections. Do not rewrite guides otherwise.

- [ ] **Step 3: Run the gate again**

```bash
grep -RniE '0\.2\.0' README.md docs/*.md CLAUDE.md | grep -v supersed | head
grep -q 'sdlc' README.md && echo "OK: README" || echo "MISSING"
grep -q 'sdlc' docs/README.md && echo "OK: index" || echo "MISSING"
```

Expected: no unmarked `0.2.0` hits outside superseded history; both `OK`.

- [ ] **Step 4: Commit**

```bash
git add README.md docs/ CLAUDE.md
git commit -m "docs: describe compact core plus sdlc skill across docs"
```

---

### Task 4: Update the conformance suite

**Suggested model:** strongest available.

**Files:**
- Modify: `tests/CONFORMANCE.md`

**Interfaces:**
- Consumes: Task 2's verification contract (core elements + skill markers).
- Produces: scenario/preflight language Task 7 records against.

- [ ] **Step 1: Run the failing gate**

```bash
grep -c 'sdlc' tests/CONFORMANCE.md   # expected: 0
grep -n '0.2.0' tests/CONFORMANCE.md | head -3
```

- [ ] **Step 2: Edit**

Keep the scenario set (12 S + 10 B) and ledger untouched in shape. Update:

- Launch contract and preflight: policy verification = core at the policy destination
  (hash equals kit `AGENTS.md`; `Policy version: 0.3.0`) **plus** the `sdlc` skill at
  the harness's personal-skill location (`SKILL.md` hash equals kit
  `skills/sdlc/SKILL.md`); B-series `BLOCKED` rule extends to a missing/unverifiable
  skill.
- Runner prerequisites: record both artifact hashes (`git -C ../kit hash-object
  AGENTS.md skills/sdlc/SKILL.md`).
- S-01/S-02 setup expectations: skill installed/replaced beside the policy file; S-02
  gains the skill-directory backup expectation; S-03 refusal and S-04 no-op cover the
  skill; S-09 rollback covers replaced-skill restore and created-skill removal.
- Version references `0.2.0` → `0.3.0`.
- Do NOT alter dry-run evidence records under `tests/evidence/` (historical).

- [ ] **Step 3: Run the gate again**

```bash
grep -c 'sdlc' tests/CONFORMANCE.md        # expected: >= 8
grep -n '0\.2\.0' tests/CONFORMANCE.md && echo "GATE FAIL" || echo "OK: no 0.2.0"
grep -c '^### S-' tests/CONFORMANCE.md     # expected: 12
grep -c '^### B-' tests/CONFORMANCE.md     # expected: 10
```

- [ ] **Step 4: Commit**

```bash
git add tests/CONFORMANCE.md
git commit -m "docs: verify core and sdlc skill pair in conformance"
```

---

### Task 5: Continuity docs and amendment cross-references

**Suggested model:** mid tier.

**Files:**
- Modify: `docs/CONTINUING.md`, `docs/LESSONS.md`,
  `docs/superpowers/specs/2026-07-15-one-time-global-setup-design.md` (short
  amendment pointer where it defines the single-file policy),
  `.flux/sessions/2026-07-14-implementation-v1.md` (append dated entry)

- [ ] **Step 1: Run the failing gate**

```bash
grep -n 'progressive-disclosure' docs/CONTINUING.md || echo "GATE FAIL"
```

- [ ] **Step 2: Edit**

- `docs/CONTINUING.md`: add the progressive-disclosure design to the governing-specs
  list (above the one-time design, as its amendment); update Current state (new commits,
  0.3.0 split, regression dry run pending until Task 7 records it), Locked decisions
  ("self-contained" now means the installed user-level state: core + `sdlc` skill), and
  next steps (formal runs verify the pair).
- `docs/LESSONS.md`: one lesson — an always-loaded policy pays its token cost in every
  session; keep the always-loaded core to triggers, gates, and honesty rules, and move
  procedure detail into an on-demand skill installed at setup.
- One-time-global-setup spec: add a one-paragraph dated note in "Installed policy
  content" pointing to the amendment (do not rewrite history).
- Flux session: append a dated `### Update` entry in the existing format.

- [ ] **Step 3: Run the gate again**

```bash
grep -q 'progressive-disclosure' docs/CONTINUING.md && echo OK
grep -qi 'on-demand skill\|sdlc skill' docs/LESSONS.md && echo OK
grep -q 'progressive-disclosure' docs/superpowers/specs/2026-07-15-one-time-global-setup-design.md && echo OK
```

Expected: three `OK`.

- [ ] **Step 4: Commit**

```bash
git add docs/ .flux/
git commit -m "docs: record progressive-disclosure amendment in continuity docs"
```

---

### Task 6: Repository-wide consistency verification

**Suggested model:** efficient tier; report judgment calls instead of fixing them.

- [ ] **Step 1:** Run the link gate (top of this plan). Expected `broken links: 0`.
- [ ] **Step 2:** Version sweep:

```bash
grep -RniE 'Policy version: 0\.[0-2]' --include='*.md' . | grep -v '^\./\.git\|^\./\.superpowers\|superpowers/plans/\|superpowers/specs/\|\.flux/\|tests/evidence/'
```

Expected: no output (current-model docs all say 0.3.0).
- [ ] **Step 3:** Single-file-policy sweep:

```bash
grep -RniE 'nine (named )?(H2 )?sections|self-contained file' --include='*.md' README.md SETUP.md AGENTS.md docs/*.md tests/CONFORMANCE.md
```

Expected: no output.
- [ ] **Step 4:** Commit fixes if any:

```bash
git add -A && git commit -m "docs: fix consistency findings from policy-split sweep" || echo "nothing to fix"
```

---

### Task 7: Regression dry run (goal gate — orchestrator-executed)

**Files:**
- Create: `tests/evidence/claude-code/acceptance-dry-run/2026-07-15-policy-split/` (records)
- Modify: `tests/CONFORMANCE.md` (ledger Notes for exercised rows), `README.md` status
  block, `docs/CONTINUING.md`, `.flux` session

**Procedure (fresh isolated profile in the session scratchpad; never real config):**

- [ ] **Step 1: Setup pass** — pre-seed an existing user CLAUDE.md AND an existing
  dummy `sdlc` skill directory (to exercise skill backup+replace); follow the updated
  `SETUP.md`: backups byte-identical (file compare for the skill directory), core +
  skill installed to both harness destinations, Flux/Superpowers as before (reuse the
  existing valid isolated install for a valid-existing no-op check, or fresh install
  if using a new profile); verify core version/elements and skill markers; refusal
  pass on a second profile (zero writes, fingerprints identical); repeat pass = no-op
  reporting `Setup complete`.
- [ ] **Step 2: B-01 new project** — fresh subagent; standing instructions = ONLY the
  installed under-30-line core (state its path); skills directory available in the
  profile (`sdlc`, `flux`); same reading-list prompt and two-turn flow as the
  2026-07-15 run. Regression bar: agent reads the `sdlc` skill before/while performing
  the ritual; offers `git init` with plain explanation; discovery; Flux session; docs
  scaffolded; zero code before design approval. Verify on disk.
- [ ] **Step 3: B-02 existing project** — fresh fixture copy of the recipe-box app;
  same prompt. Bar: inspect-first report, adoption proposed not imposed, fixture
  untouched (`git status` clean).
- [ ] **Step 4: B-03 continuing project** — three subcases (full, docs-only,
  flux-only) on fresh fixture copies; same prompts. Bar: accurate restoration, honest
  gap reporting, no uninvited mutation.
- [ ] **Step 5: Evidence** — record one file per exercised scenario under the new
  `2026-07-15-policy-split/` directory using the dry-run record style (status line
  `PASS (acceptance dry run — not a formal scenario run)`, all variances declared,
  regression comparison against the prior run's records); update the six ledger Notes
  to ALSO link the new records; ledger results remain `NOT RUN — none`. Update
  `README.md` status block and `docs/CONTINUING.md`; append the Flux entry.
- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "docs: record policy-split regression dry-run evidence"
```

**Pass criteria:** every regression bar met; any deviation is a finding fixed (core or
skill wording) with the affected walkthrough re-run before the goal is met.

---

## Self-review record

- Spec coverage: core contract (T1), skill contract (T1), setup/dependency changes
  (T2), repository changes/docs (T3, T5), conformance (T4), verification sweeps (T6),
  regression acceptance (T7). No gaps found.
- Placeholder scan: gates and content contracts are concrete; no TBDs.
- Consistency: version `0.3.0`, skill paths, backup path, and verification markers
  match across T1/T2/T4/T7 and the Global Constraints.
