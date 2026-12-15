# Application development agent rules

## Before changing code

Read `README.md`, `ARCHITECTURE.md`, `SECURITY.md`, `PRIVACY.md`, `THREAT_MODEL.md`, and the relevant screen or domain specification.

## Non-negotiable boundaries

- Staff-only product; do not create student accounts or student-facing features.
- Do not implement facial recognition, biometric identification, or automatic individual attendance decisions.
- PostgreSQL is authoritative. Redis is disposable cache only.
- Clients never access PostgreSQL, Redis, ECAP, or internal services directly.
- Authorization is enforced server-side for every object and action.
- Attendance approval is never available offline.
- Do not commit real student data, footage, credentials, tokens, or institutional secrets.
- Do not silently overwrite attendance records; preserve revisions and audit history.

## Engineering rules

- Keep the backend as a modular monolith with explicit module boundaries.
- Keep HTTP handlers thin and business rules in domain/application services.
- Keep SQL in persistence adapters and reviewed migrations.
- Use JavaScript/JSX for clients and Rust for backend code unless an ADR changes this decision.
- Every mutation requires validation, authorization, audit behavior, idempotency, and concurrency behavior.
- Every feature requires tests, documentation, security review, privacy review, and rollback notes.
- Report implemented, tested, verified, approved, and blocked states separately.
