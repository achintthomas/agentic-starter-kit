# Setup receipt — 20260715T041905Z (dry run, isolated profile)

Harnesses detected: Claude Code (CLI + config dir), Codex (CLI + config dir).
Combined confirmation: presented; user approved all parts (dry-run evaluator playing user).

## Policy
- Claude Code: existing CLAUDE.md backed up to backups/20260715T041905Z-CLAUDE.md (byte-identical: cmp verified), replaced with canonical policy. Verified: Policy version: 0.2.0, 9/9 required sections.
- Codex: AGENTS.md absent, created. Verified: Policy version: 0.2.0, 9/9 required sections.

## Flux (was absent both harnesses)
- Source: https://github.com/carveragents/flux ; lookup: git ls-remote HEAD
- Resolved commit: 2b90b568cee7d5fa75d1d13c899971dcda491b83
- Installed: ~/.claude/skills/flux and ~/.agents/skills/flux ; LICENSE + SKILL.md verified; checkout commit verified at both destinations.

## Superpowers (was absent)
- Source: https://github.com/obra/superpowers ; lookup: git ls-remote --tags (latest stable v6.1.1, no draft/prerelease markers)
- Resolved tag commit: d884ae04edebef577e82ff7c4e143debd0bbec99
- Identifiers discovered from marketplace manifest (superpowers@superpowers-dev), not hard-coded.
- Installed: claude plugin install superpowers@superpowers-dev --scope user (isolated CLAUDE_CONFIG_DIR); plugin list: version 6.1.1, enabled.
- Verified: marketplace checkout commit equals resolved v6.1.1 tag commit.
- DEVIATION NOTE: marketplace add fetched the default branch (not pinned at tag); checkout commit happened to equal the v6.1.1 release commit this run and was verified so. Catalog requires tag pinning; recorded as dry-run finding.

## Isolation
- Evaluator real config fingerprints before/after: identical (VERIFIED). No real user state touched.

Status: Setup complete (isolated profile).
