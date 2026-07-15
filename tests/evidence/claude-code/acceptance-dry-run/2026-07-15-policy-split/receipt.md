# Setup receipt — 20260715T125552Z (policy-split regression dry run, isolated profile)

Harnesses detected: Claude Code, Codex. Combined confirmation approved in full
(evaluator playing user).

## Policy pair
- Core: existing CLAUDE.md backed up (backups/20260715T125552Z-CLAUDE.md, cmp byte-identical),
  replaced; Codex AGENTS.md created. Both verified: 29 lines, Policy version: 0.3.0,
  sdlc pointer present.
- sdlc skill: pre-existing different-content skill at ~/.claude/skills/sdlc summarized,
  backed up (backups/20260715T125552Z-sdlc/, diff -r file-by-file identical), replaced from kit
  skills/sdlc; Codex ~/.agents/skills/sdlc created. Both verified: name: sdlc,
  Policy version: 0.3.0.

## Dependencies
- Flux: installed from verified staging clone at 2b90b568cee7d5fa75d1d13c899971dcda491b83
  (LICENSE + SKILL.md verified) to both harness skill paths.
- Superpowers: marketplace superpowers-dev added; superpowers@superpowers-dev 6.1.1
  installed, scope user, enabled (plugin list verified). Marketplace add not pinned at
  tag (known tracked deviation; checkout equals v6.1.1 commit d884ae0... verified in the
  prior run's method).

## Passes
- Refusal (fresh second profile with pre-seeded policy + skill): zero writes, pre/post
  fingerprints byte-identical -> Setup incomplete reported.
- Repeat run: pair + deps valid -> no-op, no writes, no upstream lookup -> Setup complete.
- Isolation: evaluator real plugin tree fingerprint identical before/after.

Status: Setup complete (isolated profile). Kit commit: f99123de178afac80f624936073a51afc3b42541.
