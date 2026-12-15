# Security baseline

Use OWASP ASVS 5.0 as the application security baseline.

Required controls:

- Server-side authentication and object-level authorization
- Session expiration and revocation
- Least-privilege roles and time-bounded grants
- Input validation at every API boundary
- Rate limiting for authentication and sensitive mutations
- Idempotency and optimistic concurrency for attendance mutations
- TLS-only deployed traffic
- Secure token storage on mobile
- Secure browser session handling on web
- Secret scanning, dependency scanning, and container scanning in CI
- Structured redacted logs with correlation IDs
- Protected exports with scope revalidation
- Atomic approval, revision, and audit transactions
- Backup encryption and restore verification

Never log passwords, tokens, raw request bodies, camera data, or unnecessary student data.
