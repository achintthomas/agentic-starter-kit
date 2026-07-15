# Setup receipt — 20260715T151822Z (core-0.4.0 regression dry run, isolated profile)

Harnesses detected: Claude Code, Codex. Combined confirmation approved in full
(evaluator playing user).

## Policy pair

- Core: existing `CLAUDE.md` (different content — "Always use tabs. Never ask before
  committing.") backed up to `backups/20260715T151822Z-CLAUDE.md`, `cmp` byte-identical,
  then replaced; Codex `AGENTS.md` created. Both verified hash-identical to the kit's
  `AGENTS.md` (8198ee78...).
- sdlc skill: pre-existing different-content skill at `~/.claude/skills/sdlc` (an older
  `SKILL.md` plus a `helper.md`) backed up to `backups/20260715T151822Z-sdlc/`, `diff -r`
  file-by-file identical, then replaced from kit `skills/sdlc`; Codex
  `~/.agents/skills/sdlc` created. Both verified hash-identical to the kit's `SKILL.md`
  (8481200e...).
- Backups re-checked after replacement: they still hold the ORIGINAL user content, not
  the kit's, and the skill backup retained every file including `helper.md`.

## Required-element verification (the check whose enumeration 0.4.0 expanded)

At both policy destinations, all eight required core elements verified present:
`Policy version: 0.4.0`, `## Entry ritual`, `## Hard gates`, `## Code craft`,
`## Security baseline`, `## Working with the user`, `## Honesty`, and the sdlc pointer.
At both skill destinations: frontmatter `name: sdlc` and a `Policy version: 0.4.0` marker
matching the core.

## Dependencies

Not installed from live upstreams in this run — see the variances in
[README.md](README.md). Flux commands and the Superpowers skills were copied into the
isolated profile from the evaluator's existing local installation so the behavior
walkthroughs had real files to consult. The dependency contract is unchanged by `0.4.0`
and was exercised against live upstreams earlier the same day
(see [../2026-07-15-policy-split/receipt.md](../2026-07-15-policy-split/receipt.md)).

## Passes

- Refusal (fresh second profile with pre-seeded policy + skill): user declines every
  part -> zero writes, pre/post fingerprints byte-identical -> `Setup incomplete`
  reported.
- Repeat run: valid pair at `Policy version: 0.4.0` at every destination -> no-op, no
  writes, no backup, no upstream lookup -> `Setup complete` reported.
- Isolation: evaluator's real configuration verified untouched by content (see
  README.md, including the method note on why an `ls`-based check gives false failures).

Status: `Setup complete` (isolated profile). Kit state: working tree at commit
0efe5fce7e4edc45f52d968f949c6996d03a68d9 plus uncommitted 0.4.0 changes.
