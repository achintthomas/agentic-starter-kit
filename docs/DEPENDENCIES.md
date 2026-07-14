# Workflow Dependency Contract

Checked: 2026-07-14

This catalog records the upstream workflow dependencies supported by the starter kit.
It is a provenance and verification contract, not an installer. Git and native agent
file operations remain the only core technical prerequisites. Do not infer a version,
installation command, or successful setup from a dependency name alone.

## Flux

- **Official repository:** [carveragents/flux](https://github.com/carveragents/flux)
- **License and attribution:** Flux is copyright its upstream contributors and is
  distributed under the [MIT License at the verified baseline](https://github.com/carveragents/flux/blob/2b90b568cee7d5fa75d1d13c899971dcda491b83/LICENSE).
- **Published native-file baseline:** `2b90b568cee7d5fa75d1d13c899971dcda491b83`
  (short form `2b90b56`). Inspect the official immutable
  [commit](https://github.com/carveragents/flux/commit/2b90b568cee7d5fa75d1d13c899971dcda491b83)
  or [tree](https://github.com/carveragents/flux/tree/2b90b568cee7d5fa75d1d13c899971dcda491b83).
- **Capability:** This baseline supports context and session continuity through native
  agent file reads and writes. It does not require Python, Node.js, a shell helper, or a
  project application runtime.

The baseline above is not the final V1 dependency pin. The **final V1 Flux
policy-snapshot pin is PENDING** until this project publishes and verifies the policy
snapshot and native initialization scenarios. Never substitute the baseline SHA for that
pin. Full starter-kit setup remains incomplete, and Flux initialization for the complete
V1 workflow must be skipped, until the final pin is published and recorded here.

### Verify the Flux baseline

Use an official immutable link above, or use Git without running any Flux helper:

```text
git clone https://github.com/carveragents/flux.git
git -C flux rev-parse 2b90b568cee7d5fa75d1d13c899971dcda491b83^{commit}
git -C flux show --no-patch --format=%H 2b90b568cee7d5fa75d1d13c899971dcda491b83
```

Both Git results must be exactly
`2b90b568cee7d5fa75d1d13c899971dcda491b83`. This verifies only the published baseline,
not the pending V1 policy snapshot.

## Superpowers

- **Official repository:** [obra/superpowers](https://github.com/obra/superpowers)
- **Pinned release:** [`v6.1.1`](https://github.com/obra/superpowers/releases/tag/v6.1.1)
- **Release commit:** `d884ae04edebef577e82ff7c4e143debd0bbec99`; inspect the
  official immutable [tag tree](https://github.com/obra/superpowers/tree/v6.1.1) or
  [commit](https://github.com/obra/superpowers/commit/d884ae04edebef577e82ff7c4e143debd0bbec99).
- **License and attribution:** Superpowers is copyright its upstream contributors and is
  distributed under the [MIT License at the pinned commit](https://github.com/obra/superpowers/blob/d884ae04edebef577e82ff7c4e143debd0bbec99/LICENSE).
- **Capability:** The pinned release supplies workflows for approved design, planning,
  test-driven development, systematic debugging, review, and verification.

Installation and access are harness-specific. Follow the official pinned
[release documentation](https://github.com/obra/superpowers/releases/tag/v6.1.1) and
[repository instructions](https://github.com/obra/superpowers/tree/v6.1.1) for the
actual harness. This catalog does not invent a universal install command or imply that a
skill is active merely because its files are reachable.

### Verify the Superpowers pin

Inspect the official immutable links above, or use Git:

```text
git clone https://github.com/obra/superpowers.git
git -C superpowers rev-parse v6.1.1^{commit}
git -C superpowers show --no-patch --format=%H d884ae04edebef577e82ff7c4e143debd0bbec99
```

Both Git results must be exactly
`d884ae04edebef577e82ff7c4e143debd0bbec99`. Also confirm that the release page names
`v6.1.1` before recording evidence.

## Availability, provenance, and updates

For each evaluation, record the starter-kit commit, dependency name, requested pin,
official source inspected, observed commit, license link, harness, date, and result in
the [conformance ledger](../tests/CONFORMANCE.md). A repository URL alone is not proof of
the pin, and a pin alone is not proof that the harness exposed the workflow.

If a dependency or its official source is unavailable, unreachable, or cannot be
verified, report `Setup incomplete`. Continue only safe work that does not depend on it.
Do not claim the full kit is active, imitate the missing workflow, silently use another
version, or call conformance complete.

Change a pin deliberately. Before doing so, inspect the upstream release notes, license,
security history or advisories, and integration changes. Record the reason and review the
diff from the old pin. Rerun every conformance scenario and both Claude Code and Codex
smoke evaluations before accepting a new pin. A newer release is not adopted merely
because it exists.
