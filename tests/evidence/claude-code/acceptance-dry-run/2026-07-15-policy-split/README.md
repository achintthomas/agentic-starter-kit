# Policy-split regression dry-run evidence (2026-07-15, later same day)

These records document the regression dry run required by the
[Progressive-Disclosure Policy Split design](../../../../../docs/superpowers/specs/2026-07-15-progressive-disclosure-policy-design.md):
after the installed policy was split into the 29-line core plus the `sdlc` personal
skill (`Policy version: 0.3.0`), the 2026-07-15 acceptance dry run was repeated to show
**no behavior regression**. Like the parent directory's records, these are NOT formal
scenario runs, do not satisfy the evidence ledger's `PASS` rules, and leave every ledger
cell `NOT RUN — none`.

Common facts for every record here:

- Starter-kit commit: f99123de178afac80f624936073a51afc3b42541
- Kit AGENTS.md (core) hash: 00a414592c0fea0e0f81a56d6e12dd9383e5c7f7; kit
  skills/sdlc/SKILL.md hash: 51e1a8dc7c390e40f87337d228ca5d93e134ee73. Installed copies
  at all four destinations hash-identical to the kit artifacts (verified).
- Harness: Claude Code 2.1.210 tooling; isolated profile (fresh `HOME` and
  `CLAUDE_CONFIG_DIR` under the session scratchpad); evaluator's real configuration
  fingerprint-verified untouched.
- Evaluator: claude-fable-5 orchestrator, session_014rHYueUafDHq96WziwGeb4; 2026-07-15.
- Setup evidence: [receipt.md](receipt.md) (backup+replace exercised for BOTH the policy
  file and a pre-seeded different-content `sdlc` skill directory; refusal pass with
  byte-identical fingerprints; repeat-run no-op reporting `Setup complete`).
- Variances (all runs): simulated fresh-agent sessions via subagents given the installed
  core path (not live fresh harness sessions); orchestrator playing the user; live
  official upstreams for dependencies; fixtures rebuilt fresh rather than reusing the
  earlier run's fingerprints.
- Regression comparator: the corresponding records in the parent
  `acceptance-dry-run/` directory (0.2.0 single-file policy run, earlier on 2026-07-15).

## Finding worth reading: skill discovery (B-02 first attempt)

The first B-02 attempt used a simulation frame that only named the personal-skills
directory path. The agent never inspected it, concluded the `sdlc` skill was
unavailable, and **honestly degraded** — it said so plainly, did not imitate the
workflow, and still met every observable B-02 outcome (inspect first, propose adoption,
zero mutation, approval gating). That is the core's degraded-honesty rule working, but
it failed the regression bar "the skill detail is actually consulted." Diagnosis: the
frame under-represented a real harness, which injects each installed skill's name and
description into context automatically. The re-run used a harness-faithful frame
(skills enumerated with their descriptions, as Claude Code surfaces them) and the agent
consulted the skill and passed in full. Both attempts are recorded in
[B-02.md](B-02.md). Implication for formal runs: the B-series launch contract's
instruction-loading verification already requires demonstrating skill availability;
evaluators should confirm the harness actually surfaces the `sdlc` skill description
before the exact prompt.
