# Acceptance dry-run evidence

These are acceptance-dry-run evidence records supporting the 2026-07-15 rework's
acceptance gate. They are NOT formal scenario runs and do not satisfy the evidence
ledger's `PASS` rules in [`tests/CONFORMANCE.md`](../../../CONFORMANCE.md).

Each record's `Status:` line reflects the dry run's own observable outcomes under the
variances that its Verdict rationale declares (for example, live official upstreams,
the orchestrator playing the user, simulated fresh-agent sessions, and per-scenario
fixture mismatches).

Canonical scenario records will live at
`tests/evidence/claude-code/<scenario-id>.md` when formal fixture-based runs occur.
Until then the ledger cells these records touch remain `NOT RUN — none`. Once a
scenario's canonical record exists, move its dry-run record into an archive
subdirectory here so two evidence files for one scenario never coexist ambiguously.
