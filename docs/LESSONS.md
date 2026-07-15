# Sessions

- [2026-07-14 — Agentic AI starter kit design](../.flux/sessions/2026-07-14-122225-agentic-ai-starter-kit.md)

# Lessons

- Design for the actual audience: tech-aware non-developers need plain-language guidance and enforced SDLC discipline, not a kit aimed at experienced developers.
- A portable agent workflow cannot require Python, Node, or a project runtime; Flux session state must remain operable through native agent file operations.
- Keep stable policy, durable project knowledge, and transient session progress separate: instructions belong in `AGENTS.md`, durable context in `docs/`, and active work in `.flux/`.
- A safe bootstrap needs explicit outcomes for repeated runs, existing instructions,
  active or malformed session state, and unreachable dependencies. Preserving state and
  reporting incomplete setup is safer than forcing initialization to appear successful.
- Stack-neutral operational templates should retain approval and evidence prompts until
  a target project supplies real owners, environments, and recovery procedures.
- Keep reference dependencies separate from implementation targets. Flux supplies a
  read-only continuity workflow for this kit to use; the starter-kit policy and bootstrap
  remain owned here, with no upstream Flux or aggregator changes.
- A starter kit for nontechnical users must ensure the agent performs dependency installation
  after informed approval; showing commands merely transfers setup work to the user.
- Resolve moving upstream policy deliberately for an absent dependency's first
  installation, then record the immutable revision actually used. Treat that record as
  evidence, not a permanent product pin. Treat a locally verified official, intact,
  enabled, discoverable installation as valid without querying upstream; preserve other
  existing states for manual follow-up instead of building V1 replacement or upgrade
  machinery.
- A kit whose value is recurring per-project behavior belongs in always-loaded,
  user-level instructions, not in a per-repository bootstrap document: a target
  repository's `BOOTSTRAP.md` was a one-time, per-project ritual that did not travel with
  the user to the next repository, while a user-level policy file installed once loads
  automatically in every project the user's agent touches afterward.
- An always-loaded policy pays its full token cost in every session, whether or not that
  session needs it: keep the always-loaded core limited to triggers, hard gates, and
  honesty rules, and move procedure detail — entry-ritual steps, document structures,
  workflow sequencing — into an on-demand skill installed at setup, so the detail loads
  only in sessions that do project work.
- A verification gate whose hits are judged acceptable must be recorded as "hit,
  accepted, because…", never reported as clean; a later review treats the mismatch
  between the gate's output and the record as a false claim.
