# Initial threat model

| Asset | Threat | Required control |
|---|---|---|
| Staff session | Token theft or replay | Secure storage, expiry, revocation, rotation, TLS |
| Attendance decision | Unauthorized mutation | Object-level authorization, audit, optimistic concurrency |
| Roster data | Excessive disclosure | Scope filters, least privilege, redacted logs |
| Export | Unauthorized download | Recheck scope, protected endpoint, audit event |
| Database | Credential compromise | Least-privilege role, secret management, network isolation |
| Cache | Stale or leaked data | TTL, scope-aware keys, no authoritative records |
| ECAP delivery | Duplicate or unknown outcome | Idempotency, reconciliation, explicit delivery state |
| CI/CD | Untrusted code access | Isolated jobs, no production secrets in pull requests |

This document must be expanded before pilot approval and reviewed with the institutional security owner.
