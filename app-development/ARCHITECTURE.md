# Production architecture

## System shape

React Native mobile and React web clients communicate with one versioned Rust/Axum API. The API is a modular monolith: one deployable backend with strict internal domain boundaries. PostgreSQL stores authoritative academic, attendance, approval, audit, idempotency, and outbox data. Redis may accelerate eligible reads but must be safe to delete.

## Backend modules

- Identity and sessions
- Authorization and staff grants
- Academic registry
- Timetable and calendar
- Class sessions
- Roster and enrollment
- Attendance and revisions
- Review and approval
- Corrections
- Audit
- Notifications
- Operations and health
- ECAP adapter boundary

Each module owns its domain rules, application services, repository interfaces, persistence adapters, routes, DTOs, tests, and documentation. Modules communicate through public commands, queries, and events. No module reads another module’s private tables through ad hoc SQL.

## Required application flow

`DRAFT → REVIEW_REQUIRED → READY_FOR_APPROVAL → APPROVED_LOCALLY → DELIVERY_PENDING → CONFIRMED_EXTERNALLY`

Failure and exception states include `CONFLICTED`, `REJECTED`, `CANCELLED`, `DELIVERY_UNKNOWN`, and `CORRECTION_REQUESTED`.

## Repository layout

```text
app-development/
├── apps/mobile/          # Faculty mobile client
├── apps/web/             # Staff monitoring and administration client
├── services/api/          # Rust modular monolith API
├── services/worker/      # Durable outbox and integration worker boundary
├── database/              # Reviewed migrations, fixtures, rollback notes
├── contracts/             # OpenAPI, event schemas, error schemas
├── packages/              # Shared client tooling and API client
├── infrastructure/       # Docker, CI, observability, backup, environments
├── docs/                  # Architecture, screens, operations, decisions
└── scripts/               # Setup, validation, database, security, release
```

## Production rules

- Handlers translate transport input and call application services.
- Domain services do not depend on Axum or SQLx.
- SQLx implementations live in infrastructure.
- Approval and audit writes commit atomically.
- State-changing requests use idempotency keys where retry is possible.
- Version conflicts are explicit and never silently resolved.
- All logs use correlation IDs and redact secrets and personal data.
