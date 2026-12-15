# FRCA Application Development Foundation

This directory is the implementation workspace for the Intelligent Academic Attendance Platform.

The application follows a production-oriented modular-monolith architecture:

- React Native faculty mobile application
- React staff web application
- Rust/Axum backend
- PostgreSQL authoritative database
- Optional Redis disposable cache
- Versioned REST contracts
- Explicit authorization, audit, privacy, and operational controls

## Current status

This is the foundation and architecture stage. Business features must not be implemented until the structure, contracts, security model, and foundation status are reviewed.

## First vertical slice

Faculty sign-in → today’s sessions → session roster → attendance draft → review → server-confirmed approval.

Student accounts, biometric identification, facial recognition, automatic absence decisions, and unapproved ECAP writes are outside the product boundary.
