# Operations Runbook

Replace prompts only after the project stack and operating environment are known. Keep
approval placeholders until the named authority has approved the action. A completed
runbook does not itself authorize deployment or another external change.

## Ownership and prerequisites

- Service or component:
- Responsible owner and backup:
- Required access and least-privilege role:
- Protected configuration or secret mechanism (never record secret values):
- Health, test, and readiness prerequisites:
- Required approval: **[name role and exact action; pending until explicitly granted]**

## Deploy

- Version or change being released:
- Environment and expected impact:
- Reviewed, stack-appropriate deployment steps:
- Health checks and success signals:
- Stop conditions:
- Required approval: **[deployment approval pending]**

## Roll back or recover forward

- Trigger and decision owner:
- Last known safe version or recovery target:
- Reviewed recovery steps:
- Data compatibility and user-impact checks:
- Verification after recovery:
- Required approval for destructive steps: **[pending]**

## Migrations

- Data or infrastructure change:
- Compatibility and rehearsal evidence:
- Backup and restore point:
- Failure and retry behavior:
- Required approval: **[migration approval pending]**

## Backups and restoration

- Data covered, schedule, retention, and location class:
- Access controls and encryption expectations:
- Restore procedure and most recent restore-test evidence:
- Recovery objectives and owner:
- Required approval for restoration or deletion: **[pending]**

## Monitoring and incidents

- Health signals, logs, metrics, alerts, and dashboards:
- Alert owner and escalation path:
- Triage, containment, communication, and recovery steps:
- Sensitive-data rules for logs and incident notes:
- After recovery: evidence collection, user follow-up, and durable lessons:
- Required approval for external communication or material security action: **[pending]**
