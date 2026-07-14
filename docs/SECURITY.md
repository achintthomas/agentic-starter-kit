# Security and Privacy

Security protects users, data, systems, and the ability to recover. Apply controls that
match the actual project and risk; a generic checklist does not prove safety.

## Protect sensitive information

Never put secrets in source code, client-delivered files, prompts, logs, test fixtures,
or documentation. Use an approved secret store or protected environment configuration.
Collect and retain only personal data the product genuinely needs, restrict access, and
define safe deletion and recovery behavior.

If a secret is exposed, do not repeat, copy, or commit it. Limit further access, tell the
user what kind of secret and locations are affected without revealing its value, and
recommend immediate revocation or rotation through the provider's protected process.
Removing a value from the latest file does not remove it from history; history repair is
a separate, potentially destructive decision requiring explicit approval and review.

## Defend trust boundaries

Treat external input as untrusted. Validate it at the authoritative boundary, encode
output for its destination, and use safe parameterization rather than constructing
commands or queries from raw values.

Authentication establishes identity. Authorization checks whether that identity may
perform each protected action or access each resource. Apply least privilege to people,
agents, services, and tokens. Keep sensitive operations on trusted server-side boundaries
when the project has a client/server split.

Log useful security events and operational context without credentials, tokens, personal
data, or sensitive payloads. Make user errors helpful without exposing internals.

## Dependencies and supply chain

Before adding or updating a dependency, assess why it is needed, its source and license,
maintenance, security history, compatibility, and version constraints. Review build
inputs and automation with the same care. Prefer less dependency surface when a small,
clear implementation is safer.

Apply stack-specific controls only when relevant: for example cross-origin restrictions,
request-forgery defenses, content security policy, secure headers, rate limits, safe file
handling, established password hashing, and encryption in transit or at rest. Record why
selected controls fit the actual architecture.

Obtain explicit approval before credential handling, material privacy or security
tradeoffs, destructive remediation, purchases, external changes, or accepting a material
risk. Record accepted risks durably. Use [deployment readiness](DEPLOYMENT-READINESS.md)
to ensure security evidence and recovery plans are present before release.
