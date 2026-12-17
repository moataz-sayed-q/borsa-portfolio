# ADR-006: Adopt Supabase as Managed Backend Infrastructure

- **Status**: Accepted — project owner approved 2026-12-17
- **Date**: 2026-12-17

## Context

Borsa Portfolio is a multi-user authenticated web application: React + TypeScript + Vite browser
client, Python + FastAPI + SQLAlchemy modular-monolith backend, and a separate Python worker role.
It needs managed database, authentication, and object storage without introducing services that
duplicate the domain layer prematurely.

PostgreSQL remains the system of record. Supabase is adopted as the managed platform that provides
PostgreSQL along with Auth and Storage.

## Decision

Use Supabase as the managed backend infrastructure:

- **Supabase PostgreSQL** — managed database; PostgreSQL remains the system of record.
- **Supabase Auth** — registration, login, session, and identity management.
- **Supabase Storage** — tenant-scoped, private object storage for uploaded investment statements
  and related files.
- **Alembic** — the single source of truth for schema migrations. Alembic-generated migrations are
  applied in development and production. Do not use Supabase schema/dashboard tooling as a parallel
  migration source; only Alembic authors and applies schema changes.

**FastAPI remains the application backend and owns all business logic**: portfolio logic, investment
transaction processing, cash movements, holdings calculations, financial calculations, statement
parsing and imports, data validation, analytics, and future AI integrations. Supabase provides
managed infrastructure services only. Supabase must not replace domain behavior, portfolio rules,
financial calculations, or import processing with platform-provided or generated queries/functions.

## Authentication and authorization

- Sign-in and session handling are handled by Supabase Auth.
- FastAPI validates every request's Supabase-issued access token server-side (signature, issuer,
  audience, expiry, and identity claim) before processing it.
- Identity (who the user is) is authenticated by Supabase Auth; authorization (what the user may
  access) is enforced inside FastAPI application/domain code on every read, write, async job, and
  export. Never trust a client-supplied owner identifier.
- Supabase service-role keys and database credentials MUST NOT reach the frontend. They are
  backend-only secrets held in the local `.env` file during development and injected from a managed
  secret store in production. The web client only receives frontend-safe Supabase configuration and
  user-facing tokens.

## Database and Row Level Security

RLS is defense-in-depth, not the security boundary. Do not assume that enabling RLS alone guarantees
security.

- Enable RLS on user-owned tables and apply policies keyed on the verified application identity.
- Preferred pattern: application code sets a per-request user context and every query filters on
  the verified `user_id` explicitly.
- If privileged credentials bypass RLS (for example, a service-role connection or direct SQL),
  ownership checks inside the application are mandatory and tested; RLS bypass is documented and
  treated as an operational risk, not a reason to trust the query layer.
- Database roles are least-privilege: the application role has no superuser/BYPASSRLS privileges;
  migrations run under a separate deploy-time role.

## Storage

- Upload files to private Supabase Storage buckets. Files are never public by default.
- Objects are addressed by tenant-scoped keys (e.g., `user-<id>/...`).
- Access is via signed URLs minted server-side; no public URLs are returned.
- Enforce content type, size, and owner filtering before upload/download; parsing happens in the
  backend/worker, not in the frontend.

## Migrations

- One clear source of truth: Alembic. All schema changes are authored as Alembic migrations and
  applied via the deploy step (`alembic upgrade head`), both locally and in production through CI/CD.
- Do not author conflicting schema changes through Supabase dashboard tools.
- Document the migration commands and the deploy mechanism in the developer quickstart.

## Alternatives

- Self-hosted PostgreSQL + custom OIDC + custom object storage: greater control and portability,
  but higher operations burden; deferred to a measured scale/compliance need.
- Supabase as an application backend that replaces FastAPI: rejected. Supabase provides infrastructure
  services only; domain behavior, calculations, imports, and analytics stay in FastAPI.
- Supabase-native/dashboard migrations as the primary schema path: rejected as a parallel or
  competing migration source.

## Consequences

- Managed backups, storage, auth, and reduced operational burden; supported path to scale.
- Vendor lock-in and data-processing/residency obligations: Supabase processes data off-premises;
  a legal review of data processing, region, sub-processors, residency, and exit portability remains
  a production gate.
- RLS policy coverage, per-request identity context, and token-validation strategy must be tested
  before production; RLS alone is never treated as sufficient.
- SQLAlchemy + Alembic + Supabase requires connection pooling and session-context testing; verify
  before production.

## Revisit when

Regional/residency or auditability requirements exceed Supabase's offerings, or measured scale/cost
of managed services is worse than self-hosting. Any reversal must retain the same domain boundaries,
authorization in FastAPI, and adapter interfaces.
