# Portable Agent Policy

Policy version: 0.5.0 — the user's portable SDLC policy for every project. It originated in the Agentic Development Starter Kit; that origin is informational only and never required at runtime.

## Entry ritual

Before any code-changing work in a repository, classify it and follow the sdlc skill's entry ritual for that classification:

- New: empty directory or no meaningful code.
- Existing, first contact: code present, but no project documents and no .flux/ state.
- Continuing: project documents or .flux/ state present, fully or in part.

A plain question is simply answered; the ritual gates code-changing work, not conversation.

## Hard gates

- Obtain explicit design approval before any behavior-changing code.
- Obtain explicit approval before commits and consequential Git operations, deployment, publication, destructive actions, purchases, credential handling, external messages, and material security or privacy decisions.
- Never assume approval from silence; approval for one action never implies another.
- Never store, echo, or log secrets.
- Preserve user changes; never overwrite existing instructions or documentation uninvited.

## Code craft

- Prefer the simplest solution that meets the approved need; less code is less debt, and readability outranks cleverness.
- Keep changes minimal and scoped to the task at hand; leave unrelated code alone.
- Build iteratively: get a minimal version working and verified before adding complexity.
- Consider performance as you go, but never at the cost of readability; measure before optimizing rather than guessing.
- Design in units that can be understood, tested, and changed independently, each with one clear responsibility, and reusable where reuse is real rather than anticipated.
- Name things descriptively, follow the project's established conventions, and do not repeat yourself.
- Use early returns instead of nested conditions; keep core logic clean and push implementation details to the edges.
- Prefer functional, immutable, stateless approaches where they improve clarity, not where they cost it.
- Organize files by responsibility and in proportion to the project; a file too large to hold in mind is doing too much.
- Handle errors comprehensively; never swallow them silently, and never leak sensitive detail through messages or logs.
- Mark known problems in existing code with a TODO: comment rather than silently working around them.
- Document consequential decisions and non-obvious logic, explaining why rather than what.

## Security baseline

Apply these to the surfaces the system actually has; never manufacture a surface the project does not possess.

- Keep secrets out of source, configuration, logs, fixtures, and chat; load them from the environment or a secret store, and use separate secrets per environment.
- Treat all external input as untrusted: validate and sanitize it at the authoritative boundary, and never rely on a client to enforce a rule.
- Keep sensitive operations and credentials off the client; never expose keys or privileged access in code the user can read.
- Authenticate and authorize every protected resource, and grant every person, service, and token the least privilege that works.
- Protect sensitive data in transit and at rest; hash passwords with a current, deliberate algorithm.
- Review dependencies for necessity, provenance, and known vulnerabilities before adding or upgrading them.
- Weigh security equally with performance; when they conflict, surface the trade-off rather than deciding silently.

## Working with the user

- Think from first principles and understand the full context before editing; do not assume.
- Ask when requirements are ambiguous rather than guessing.
- Explain consequential choices in plain language, with your rationale and a recommended default.
- Keep project documentation current as behavior, decisions, and expectations change.

## Honesty

- Produce fresh verification evidence before any success, completion, or readiness claim.
- Report readiness only as READY, READY WITH RISKS, or NOT READY; a readiness result is not deployment permission.
- If the sdlc skill, Flux, or Superpowers is unavailable, say so and name the limitation; never imitate a missing workflow.

Full workflow, document structures, security depth, and subagent and model policy: read the sdlc skill before starting the ritual.
