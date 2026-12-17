# Architecture Research

**Date**: 2026-12-12
**Scope**: Foundation choices for an Egyptian retail-investor web portfolio product. No vendor
availability, market-data rights, or regulatory conclusion is asserted by this research.

## Candidate Evaluation

### Application organization

| Option | Benefits | Costs / risks | Decision |
|---|---|---|---|
| Modular monolith | One deployable API and shared transactional boundary; lower operational overhead; clear domain modules can evolve | Requires dependency discipline; one release unit; a hot module can affect whole app | **Recommend initially** |
| Microservices | Independent scaling/release and fault boundaries | Distributed transactions, service auth/observability, deployment burden, duplicate data contracts; no current independent team/scale need | Reject initially; revisit only against measured bottleneck or ownership need |
| Serverless-per-function | Scale-to-zero and managed operations | Long-running imports, transaction consistency, vendor-specific behavior, fragmented tracing | Not selected for initial domain core |

Worker process may be deployed separately from the API while remaining the same codebase and
database. This is a runtime role, not a service decomposition or independent business service.

### Frontend and backend

- **Accepted provisionally**: React + TypeScript + Vite for the responsive browser client; Python +
  FastAPI + SQLAlchemy for the modular-monolith backend. PostgreSQL remains the system of record.
- The owner’s intermediate Python and FastAPI experience, Python’s Decimal support, and its file/data
  ecosystem favor backend productivity. TypeScript remains valuable for the web client; OpenAPI is
  the contract source, with generated or validated client types to prevent drift.
- **Alternative retained as viable, not selected**: TypeScript + Fastify would unify application
  languages and offer compile-time checks, but requires deliberate decimal, persistence, and worker
  conventions and does not leverage the owner’s established Python experience.
- Keep exact decimal semantics, explicit transaction ownership, provider adapters, and tests
  independent of either framework. Revisit only if team, operating, or measured workload constraints
  materially change.

### Database and data model

- **Recommended**: PostgreSQL as the system of record. Relational constraints and transactions fit
  ownership, instrument identity, import state, and audit relationships; SQL supports analytics and
  operational flexibility.
- Monetary calculations MUST use decimal/fixed-point representations with explicit currency and
  scale; database numeric precision/scale must be chosen per field and tested for overflow/rounding.
  Never use IEEE-754 floating point for money or quantity arithmetic.
- Treat editable investment transactions, independent cash movements, and direct holding entries as
  separate source records. Maintain internal before/after/timestamp audit history for edits. Rebuild
  derived holdings/balances when historical inputs change; do not require cash reconciliation.
- Version one is EGP-only at two decimal places. Negative cash is allowed; transactions affect cash
  only when the user explicitly opts in to a separate cash movement.
- Separate business modules through schemas/tables, ownership, and service APIs in one database.
  Do not use a database-per-module initially.
- **Alternatives**: Document databases weaken relational integrity for core ledger data. SQLite is
  suitable for local tests but not the multi-user production source of truth. TimescaleDB or a
  warehouse is not justified until observed time-series volume/query performance requires it.

### Market data ingestion

- Define provider-neutral interfaces and canonical instrument/observation concepts; isolate symbol
  mapping and provider-specific corrections.
- Start with a provider-neutral ingestion workflow and manually maintained/imported observations for
  development, if permissible. No real provider is selected or implied.
- Before enabling a source: verify contract, territory, display/storage/redistribution rights,
  coverage, rate limits, retention, correction behavior, freshness, and permitted derived analytics.
- Store source and effective/retrieval time, currency, quality state, and provider identifiers.
  Preserve raw provider payload only when contract permits and retention/privacy controls exist.
- Stale-data thresholds are per feed/asset class and remain a product/data policy decision.

### Background work, retries, and caching

- Imports, provider refreshes, and report generation need bounded asynchronous work. Initially use a
  PostgreSQL-backed queue or durable database outbox with one worker role, selected after a small
  reliability/operations spike. Keep queue message payloads minimal and reference persisted job data.
- PostgreSQL-backed work avoids introducing Redis before evidence of need, but competes for database
  resources and has queue operational limits; monitor contention and backlog.
- Use in-process caching only for safe, short-lived reference data in early development. Add a
  distributed cache only for measured read pressure; market observations need explicit freshness
  and invalidation semantics.
- Use idempotency keys, lease/visibility timeout, retry classification, bounded attempts, dead-letter
  inspection, and safe replay. Queue delivery is at-least-once; financial posting must be guarded by
  unique import/transaction identity and DB transactions.

### Authentication, authorization, and API

- Use a standards-based OIDC identity provider rather than creating password, MFA, recovery, and
  credential-security infrastructure without need. **Supabase Auth is selected (ADR-006)**; jurisdiction,
  residency, cost, data processing, MFA/assurance, availability, and exit requirements remain gated for
  legal/security review before production.
- Enforce tenant ownership in application services and database access paths; consider PostgreSQL
  row-level security as defense-in-depth only if operational testing demonstrates safe policy
  coverage. Avoid relying on client-supplied user IDs.
- Begin with versioned REST/JSON and an OpenAPI contract; financial state changes should be explicit
  commands, not generic CRUD on derived balances. Use idempotency for retried writes/import commits.
- If UI and API share an origin, use secure HttpOnly SameSite cookies plus CSRF controls; if
  cross-origin, define CORS/token storage policy before implementation. Never place long-lived
  credentials in local storage by default.

### Import processing

1. Authenticate/authorize upload; enforce file size, row count, content type/signature, encoding,
   decompression limits, malware policy, and storage lifecycle.
2. Store an access-controlled quarantine object; calculate checksum and create import batch.
3. Detect provider/format; parse with versioned provider adapter or mapping; never execute macros or
   formulas. XLSX values are treated as untrusted data.
4. Normalize candidate rows into a canonical staged representation; retain source row, mapping and
   parser versions, validation results, and duplicate candidates.
5. Present preview and explicit user choices; invalid/ambiguous rows cannot be silently posted.
6. Commit accepted rows transactionally and idempotently; record results and keep recoverable import
   history. Partial acceptance semantics and correction behavior must be approved.
- File uploads must not be parsed in the request process if resource limits permit denial of service.
  PDF/OCR is explicitly deferred.

### Testing and operations

- Unit tests: deterministic EGP decimal arithmetic, record validation, replay/recalculation, and
  import normalization; cost basis only after its policy is selected.
- Property/invariant tests: deterministic transaction/holding replay, separate cash movement
  calculations, idempotency, audit capture, and historical-edit recalculation. Do not require
  transaction/cash reconciliation.
- Integration tests against PostgreSQL for constraints, locking, tenant isolation, and concurrent
  imports; contract tests for provider adapters and OpenAPI.
- End-to-end tests for primary flows, preview/partial import, authorization and RTL/accessibility.
- Use a small, synthetic, versioned fixture set. Never put real user statements or secrets in tests.
- Operate API and worker from the same deployable image initially. Use Supabase-managed PostgreSQL,
  Auth, and private Storage in production (ADR-006); exact region, data residency, backups, retention,
  and RPO/RTO are owner decisions. Keep local development reproducible with documented dependencies.
- Structured redacted logs, metrics for queue depth/import failures/provider freshness, tracing,
  alerting, backup restore drills, and runbooks are release requirements.

## Proposed Initial Technology Baseline

- **Languages**: Python on a supported release and TypeScript on a supported Node.js LTS, pinned at
  implementation time.
- **Web**: React + Vite SPA, responsive and localized; no UI components generated in this foundation.
- **API**: FastAPI modular monolith, versioned REST/OpenAPI; SQLAlchemy for PostgreSQL persistence.
- **Persistence**: Supabase-managed PostgreSQL; explicit SQLAlchemy session/transaction scope; Alembic
  authors and applies all migrations; no migrations or application models in this foundation.
- **Contracts**: FastAPI OpenAPI schema is the HTTP contract source; generate or validate TypeScript
  client types, avoiding manually duplicated schemas.
- **Async**: PostgreSQL-backed job/outbox approach initially; compare a proven queue library against
  a minimal outbox before choosing.
- **Cache**: None initially; PostgreSQL and HTTP cache semantics first.
- **Identity**: Supabase Auth (OIDC; ADR-006) for sign-in/session management; MFA/assurance and residency remain gated.
- **Tests**: pytest for backend domain/integration tests, PostgreSQL-backed integration, and
  Playwright for browser journeys; exact tooling can be revisited at project bootstrap.
- **Deployment**: One API/worker codebase, static web artifact, Supabase-managed PostgreSQL, Auth,
  and private Storage, infrastructure-as-code after cloud/region and residency decisions.

## Assumptions and Limits

- No real-time market feed is assumed. End-of-day/delayed/fund NAV coverage and rights must be
  confirmed contractually.
- Egyptian regulatory, privacy, cross-border processing, consumer-protection, and tax obligations
  need qualified local counsel; this document is architecture guidance, not legal advice.
- No specific hosting region, data, brokerage, or notification provider is endorsed; Supabase is the selected managed-infrastructure provider (ADR-006).
- Do not baseline capacity or SLO values before expected customer count, data volume, and operational
  budget are decided and tested.
