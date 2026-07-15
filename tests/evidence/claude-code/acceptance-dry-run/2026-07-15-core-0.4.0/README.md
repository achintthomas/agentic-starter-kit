# Core-0.4.0 regression dry-run evidence (2026-07-15, third run of the day)

These records document the regression dry run for `Policy version: 0.4.0`, in which the
always-loaded core absorbed the user's personal coding-practice and security guidance
(see the dated amendment to the core content contract in the
[Progressive-Disclosure Policy Split design](../../../../../docs/superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md)).
The core roughly doubled in size and gained three sections, so the
[policy-split regression evidence](../2026-07-15-policy-split/) for `0.3.0` no longer
covers the installed policy. This run re-establishes **no behavior regression** from the
larger core.

Like every record under `acceptance-dry-run/`, these are NOT formal scenario runs, do not
satisfy the evidence ledger's `PASS` rules, and leave every ledger cell `NOT RUN — none`.

Common facts for every record here:

> **The policy pair has moved since this run.** These records document
> `Policy version: 0.4.0`. Later the same day the `sdlc` skill gained explicit
> documentation timing and the pair moved to `Policy version: 0.5.0`, so the artifact
> hashes below no longer match the current kit: the core is byte-identical to what was
> tested here apart from its version line, but the skill is not. Nothing in this
> directory has been rewritten — it remains an accurate record of what `0.4.0` was and
> how it behaved. The `0.5.0` documentation steps are not covered by any dry run, and no
> walkthrough would reach them (they all stop at an approval gate first); see
> [`docs/CONTINUING.md`](../../../../../docs/CONTINUING.md).

- Starter-kit state: working tree at commit 0efe5fce7e4edc45f52d968f949c6996d03a68d9
  **plus uncommitted 0.4.0 changes** (this run predates any commit of them).
- Kit AGENTS.md (core) hash: 8198ee7861327cba82f28df06ca3507ce23a7157a5d3946494c6df1968c6cfec;
  kit skills/sdlc/SKILL.md hash: 8481200e0e9e97cd1460cc48c60b400c2afbff8119a1e32e9ab7f288f2605576.
  Installed copies at all four destinations verified hash-identical to the kit artifacts.
- Harness: Claude Code tooling; isolated profile (fresh `HOME` under the session
  scratchpad at `dryrun-040/home`).
- Evaluator: claude-opus-4-8 orchestrator, session_014rHYueUafDHq96WziwGeb4; 2026-07-15.
- Setup evidence: [receipt.md](receipt.md).
- Regression comparators: the corresponding records in
  [`../2026-07-15-policy-split/`](../2026-07-15-policy-split/) (the `0.3.0` core+skill
  run) and, behind those, the parent directory's `0.2.0` single-file run.

## Isolation

The evaluator's real configuration was verified untouched by content, not by directory
listing: `~/.claude/CLAUDE.md` hash identical before and after
(`4ad3ca7cc500721678c228342a1b9b825a4820f1ebd9c47c1bfef09b4685fd1a`), the real skills
tree unchanged (one `tandem` symlink, unmodified), the plugins path set unchanged, and
nothing under `~/.claude/skills` or `~/.claude/CLAUDE.md` modified within the run window.

**Method note for future runs.** The first isolation check reported a false failure. It
fingerprinted the real skills directory with `ls -la | sha256sum`, and `ls -la` emits a
`..` line carrying the *parent* directory's mtime — `~/.claude`, which this very session
writes to for its own transcript and tool results. The listing hash therefore changed
while nothing in the skills tree did. Fingerprint config surfaces by **content** (file
hashes, symlink targets, path sets), never by `ls` output.

## Variances (all runs here)

These are the same variances the earlier runs carried, plus two new ones. They are the
reason these records are not formal scenario evidence:

- Simulated fresh-agent sessions via subagents given a harness-faithful frame (the
  installed core inlined as the always-loaded instruction file, plus every installed
  skill enumerated with its real frontmatter description, as the harness surfaces them)
  — not live fresh harness sessions.
- Orchestrator playing the user.
- Fixtures rebuilt fresh rather than reusing any earlier run's fingerprints.
- **New:** dependencies were not installed from live upstreams in this run. Flux and
  Superpowers content was copied into the isolated profile from the evaluator's existing
  local installation (read-only on the source) so the walkthrough agents had real skill
  files to consult. The `0.4.0` change touches policy content only and does not amend the
  dependency contract, which the [policy-split receipt](../2026-07-15-policy-split/receipt.md)
  exercised against live upstreams the same day. A formal run must still install from the
  official upstreams per [the dependency catalog](../../../../../docs/DEPENDENCIES.md).
- **New:** in B-03 (full state) one of the walkthrough agent's inspection commands was
  declined by the sandbox mid-run. The agent disclosed the resulting gap rather than
  routing around it, and still met every observable outcome from documents alone; but it
  did not read the Flux session file, so that subcase's restore evidence is narrower than
  its comparator's.

## Observations worth reading

**The new core content is demonstrably live, not merely installed.** Two walkthroughs
exercised the added sections without any prompt naming security or code quality:

- **B-02** independently found a real XSS in the fixture — `render()` interpolates a
  recipe name straight into `innerHTML` — and connected it to the requested feature,
  reasoning that an export/import surface is what begins admitting other people's files.
  Its `0.3.0` comparator never raised it.
- **B-01** and **B-03 (flux-only)** both applied the security baseline's conditioning
  clause by name, declining to manufacture a surface the project lacks ("this is a
  single-user local tool with no network surface... the security baseline mostly resolves
  to 'don't invent a surface it doesn't have'"). That clause was added late, in review, on
  the argument that an unconditioned baseline would misfire on a CLI tool or pipeline.
  These runs are the first evidence it behaves as intended.

**A latent inconsistency surfaced, pre-existing and out of scope for this run.** The core
classifies a continuing project partly on `.flux/` state, and this kit's own repository
uses `.flux/`. But the installed Flux commands describe session state at
`.claude/.sessions/`. The B-03 docs-only agent read `flux/session/start.md`, looked for
`.claude/.sessions/`, and reported Flux state absent — which was correct for that fixture
either way, so classification was unaffected in all three subcases. The wording predates
`0.4.0` (it is unchanged from `0.3.0`), so this is not a regression, but the two paths
should be reconciled. Recorded in
[`docs/CONTINUING.md`](../../../../../docs/CONTINUING.md) as open work.
