# Progressive-Disclosure Policy Split

## Status and relationship to prior designs

Approved 2026-07-15. This design amends the
[One-Time Global Agent Setup](2026-07-15-one-time-global-setup-design.md) design's
policy-packaging decision. Everything else in that design — the one-time adoption model,
setup orchestration, backup/replace and refusal semantics, dependency behavior, project
entry ritual semantics, and conformance approach — remains in force. Where the earlier
design says the policy is a single self-contained always-loaded file, this design takes
precedence.

User decision recorded 2026-07-15: reduce the always-loaded `AGENTS.md` policy to under
30 lines by progressive disclosure, with **no regression in behavior**. The
"self-contained" promise is preserved at the level of the installed *user-level state*
rather than a single file: after setup, everything the agent needs exists on the user's
machine, and nothing depends on this repository.

> **Read first, amendment 2026-07-15:** the under-30-line limit and under-600-token
> budget this design states — including in the Summary immediately below — were
> superseded at `Policy version: 0.4.0`. See the dated amendment under
> [The core content contract](#the-core-agentsmd-content-contract); it governs the core's
> size and content going forward. The two-artifact split itself is unchanged.

## Summary

The installed policy splits into two artifacts, both installed by the one-time setup:

1. **The core** — this repository's root `AGENTS.md`, under 30 lines, installed verbatim
   to each harness's user-level instruction file exactly as before. It carries only what
   must be in context every session: the project entry ritual trigger, the hard approval
   and secrets gates, the honesty rules, and one pointer to the `sdlc` skill.
2. **The `sdlc` personal skill** — a new `skills/sdlc/SKILL.md` (plus reference files if
   needed) in this repository, installed at setup to `$CLAUDE_CONFIG_DIR/skills/sdlc`
   (else `$HOME/.claude/skills/sdlc`) for Claude Code and `$HOME/.agents/skills/sdlc`
   for Codex — the same personal-skill mechanism Flux already uses. It carries the full
   detail the core no longer holds: the per-classification entry-ritual procedures, the
   four required project-document structures, the workflow sequence and Superpowers
   skill mandates, session continuity with Flux, subagent and model right-sizing, and
   the security essentials beyond the core's hard gates.

The always-loaded cost drops from roughly 2,500 tokens to under 600; the detail loads
only in sessions that do project work.

## The core (`AGENTS.md`) content contract

Under 30 lines total including the title. It must contain, in plain imperative language:

- Identity: portable SDLC policy for all of the user's projects; `Policy version: 0.3.0`;
  informational provenance (one line, no runtime dependency on the kit repository).
- **Ritual trigger:** before any code-changing work in a repository, classify it — new,
  existing (first contact), or continuing (project docs or `.flux/` state present, fully
  or in part) — and follow the `sdlc` skill's entry ritual for that classification. A
  plain question is just answered; the ritual gates code-changing work, not conversation.
- **Hard gates** (cannot wait for a skill load): explicit design approval before
  behavior-changing code; explicit approval before commits and consequential Git
  operations, deployment, publication, destructive actions, purchases, credential
  handling, external messages, and material security or privacy decisions; never store,
  echo, or
  log secrets; preserve user changes and never overwrite existing instructions or
  documentation uninvited.
- **Honesty rules:** fresh verification evidence before any success claim; readiness
  only as `READY`, `READY WITH RISKS`, or `NOT READY`; a readiness result is not
  deployment permission; if the `sdlc` skill, Flux, or Superpowers is unavailable, say
  so and never imitate a missing workflow.
- **Pointer:** full workflow, document structures, and subagent and model policy live in
  the `sdlc` skill; read it before starting the ritual.

The core must contain no Markdown links, repository paths, personal paths, secrets,
language-runtime requirements, or fixed dependency pins.

> **Amendment, 2026-07-15:** `Policy version: 0.4.0` supersedes the under-30-line limit
> and the under-600-token budget wherever this design states them — the Summary,
> Repository changes, Acceptance, and Verification sections as well as this one —
> together with this section's content enumeration. The user directed that the
> always-loaded core also carry their personal coding-practice and security guidance,
> judging the core the driver the agent relies on every turn and accepting a larger
> always-loaded cost to make it robust. The core is no longer line-bounded and costs
> roughly 1,000 tokens; no line count is restated here, because a count in a governing
> document only drifts from the artifact it governs. The core now
> carries, in addition to the identity, ritual trigger, hard gates, honesty rules, and
> skill pointer specified above: a **code craft** baseline (simplicity, minimal scope,
> iterative build, performance bounded by readability, independently testable units,
> descriptive naming and DRY, early returns, core logic clean of edge detail, functional
> style where it clarifies, file organization by responsibility, comprehensive error
> handling, `TODO:` marking, and documenting decisions and non-obvious logic); a
> **security baseline** (conditioned on the surfaces the system actually has: secrets
> handling, untrusted input, credentials off the client, authentication/authorization and
> least privilege, data in transit and at rest, dependency review, and the
> security-versus-performance trade-off); and **working with the user** (first
> principles, asking when ambiguous, plain-language rationale with a recommended default,
> and keeping documentation current). The rule that each rule is stated once across the
> pair still holds, as do the no-links and no-paths constraints. The split criterion is
> restated in [`docs/LESSONS.md`](../../LESSONS.md): the core carries what shapes judgment
> before the agent knows what it is building, or whose loss would go unnoticed if the
> skill were never consulted; lookup-grade detail goes to the skill. The pair's version
> markers move together and must always match; this amendment does not fix them at any
> particular value, and the current value is recorded in
> [`docs/CONTINUING.md`](../../CONTINUING.md) rather than restated here. This amendment
> was implemented directly, without the spec/plan cycle, at the user's explicit direction.
> This section is left as written for history; the amendment governs going forward.
>
> **Follow-on, 2026-07-15:** at `Policy version: 0.5.0` the `sdlc` skill gained explicit
> documentation timing — documentation steps in the workflow sequence, a trigger tying
> `docs/DECISIONS.md` entries to design approval, concrete `docs/CONTINUING.md` update
> points, and a rule carrying documentation in the same commit as the code it describes —
> applied proportionately rather than as a completion blocker. The core is unchanged; its
> marker moved only to keep the pair matched. The `0.4.0` core was regression-dry-run;
> this skill change was **not**, and no walkthrough would reach its documentation step,
> because every walkthrough stops at an approval gate first. Only a formal run carrying
> work through to completion can evidence it. See
> [the 0.4.0 evidence](../../../tests/evidence/claude-code/acceptance-dry-run/2026-07-15-core-0.4.0/)
> and the honest limits recorded with it.

## The `sdlc` skill content contract

`skills/sdlc/SKILL.md` uses the same personal-skill format Flux uses (YAML frontmatter
with `name: sdlc` and a `description` that triggers on starting work in any repository,
followed by Markdown instructions). It must carry, without behavioral change from the
0.2.0 policy:

1. The full project entry ritual: per-classification procedures for new, existing
   (first contact), and continuing projects, including the partial-state rule (restore
   what is present, report gaps, offer to create missing pieces), the `git init` offer
   with plain-language explanation, and inspect-before-change for existing projects.
2. The required project documents and their inline structures: `docs/project-overview.md`,
   `docs/DECISIONS.md`, `docs/CONTINUING.md`, and the on-demand `docs/RUNBOOK.md`;
   preserve populated documents, create only what is missing.
3. Workflow discipline: discovery → design approval → written plan → TDD → review →
   verification → readiness assessment, with the same Superpowers skill mandates as the
   0.2.0 policy and the honest degraded-behavior rule.
4. Session continuity with Flux through native file operations; durable facts in project
   docs, transient progress in the active session; preserve and report active or
   malformed Flux state.
5. Subagents and model right-sizing, carried over unchanged.
6. Security essentials beyond the core's hard gates (environment-based configuration,
   server-side validation, least privilege, dependency hygiene, exposed-credential
   handling).
7. A version marker matching the core (`Policy version: 0.3.0`) so setup can verify the
   pair as one unit.

The skill must be self-contained on the user's machine and must not reference this
repository at runtime.

## Setup and dependency changes

- The `sdlc` skill is **kit content installed during the policy step**, not a
  third-party dependency: `SETUP.md`'s "Install the policy" section installs the core to
  each policy destination *and* copies `skills/sdlc/` from the kit checkout to each
  harness's personal-skill location, then verifies both (core: version marker and
  required elements; skill: `SKILL.md` present with matching version marker). No
  upstream resolution applies — the skill's provenance is the recorded kit commit.
- Existing state handling mirrors the policy file: an existing `sdlc` skill directory is
  summarized, backed up byte-identically under
  `$HOME/.agentic-starter-kit/backups/<UTC-timestamp>-sdlc/`, and replaced only under
  the combined confirmation; declining skips it with zero writes; rollback restores the
  backup or removes a newly created directory and verifies the destination state.
- Flux and Superpowers behavior is unchanged.
- The combined confirmation lists the skill destinations alongside the policy files.

## Repository changes

- `AGENTS.md` → the under-30-line core (remains this repository's own policy; the
  in-repo `skills/sdlc/` provides the detail for contributors here).
- New `skills/sdlc/SKILL.md` carrying the relocated 0.2.0 policy content.
- `SETUP.md`, `docs/DEPENDENCIES.md` (only where it describes what setup touches),
  `README.md`, affected guides, `docs/GLOSSARY.md` (user-level policy / one-time setup
  entries mention the skill), `docs/CONTINUING.md`, `docs/LESSONS.md`: updated
  consistently.
- `tests/CONFORMANCE.md`: S-series setup scenarios verify the skill install, backup,
  refusal, no-op, and rollback alongside the policy file; B-series preflight verifies
  the core at the policy destination *and* the `sdlc` skill's presence and content hash;
  the launch contract's policy-verification markers change to the 0.3.0 core plus skill.
- Version bump: `Policy version: 0.3.0` in core and skill.

## Acceptance: regression dry run

In a fresh isolated profile (never the evaluator's real configuration), repeat the
2026-07-15 acceptance dry run under the amended acceptance rule (simulated fresh-agent
sessions with recorded variances):

1. Setup installs core + skill + dependencies through the same backup, refusal, and
   repeat-no-op passes, and verification covers the new skill artifacts.
2. The B-01 (new), B-02 (existing), and B-03 (continuing, including docs-only and
   flux-only subcases) walkthroughs run with agents whose only standing instructions
   are the under-30-line core (skills available in the profile). **No regression:**
   every observable outcome that passed in the 2026-07-15 dry run must pass again —
   the ritual fires from the core, the skill detail is actually consulted, and the
   same gates hold (no code before design approval, inspect-first, accurate context
   restoration, fixtures untouched where required).
3. Evidence is recorded beside the prior run's records with the same honesty rules
   (variances declared; ledger cells remain `NOT RUN`).

## Verification for this rework

- `wc -l AGENTS.md` < 30; estimated always-loaded size under 600 tokens.
- All internal links resolve; cross-document consistency (paths, `0.3.0`, status
  strings) holds; no behavioral requirement from the 0.2.0 policy is dropped — each
  0.2.0 policy element must be traceable to the core or the skill.
- The regression dry run above passes.
