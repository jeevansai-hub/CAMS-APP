# ADR-001: Modular monolith

## Status

Accepted as the initial implementation direction; subject to compatibility and institutional review.

## Decision

Use one Rust/Axum deployable backend containing strict domain modules. Use PostgreSQL as the authoritative store and keep Redis optional and disposable.

## Rationale

The pilot needs transactional approval, auditability, simple deployment, and clear ownership. Internal boundaries allow later extraction if measured scale or fault-isolation requirements justify it.

## Consequences

The team must enforce module boundaries, avoid shared database shortcuts, maintain contract tests, and instrument the application before considering service extraction.
