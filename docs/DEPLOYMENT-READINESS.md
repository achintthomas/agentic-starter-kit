# Deployment Readiness

Readiness answers “is this change sufficiently evidenced and recoverable to consider a
release?” It does not grant permission to deploy.

## Readiness contract

- **READY:** all required checks pass and no material risk remains.
- **READY WITH RISKS:** all required checks pass, but disclosed material risks remain and
  the appropriate person has explicitly accepted them.
- **NOT READY:** a required check, evidence item, configuration, dependency, migration,
  recovery measure, or approval is missing.

Use current evidence. A previous run, a document that says a check exists, or another
agent's unsupported report is not enough.

## Evidence to assess

Confirm the approved scope and review are complete; tests, builds, security checks, and
targeted checks pass; and the final change is understood. Then assess:

- environment-specific configuration and protected secret delivery;
- data migrations, compatibility, rehearsal, and safe failure behavior;
- backups, restore testing, retention, and ownership;
- observability through monitoring, logs, alerts, service health, and clear responders;
- a practical rollback or forward-recovery plan with clear triggers;
- incident triage, containment, communication, recovery, and learning; and
- known risks, dependencies, costs, and required approvals.

Use the runbook document structure defined in [the sdlc skill](../skills/sdlc/SKILL.md),
installed alongside [the policy core](../AGENTS.md), to record operational details.
Mark irrelevant items with a reason rather than pretending they were tested.

An agent may prepare deployment configuration, migration plans, checklists, and rollback
instructions within the approved scope. It must not deploy, publish, purchase resources,
send external messages, or make a material security decision without explicit approval
for that exact action. If approval or evidence is missing, report `NOT READY` and the
safest next step.
