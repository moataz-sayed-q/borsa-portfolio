# Borsa Portfolio Architecture

**Status**: Proposed baseline, pending product-owner and legal/security review
**Date**: 2026-12-12
**Scope**: Initial Egyptian-investor web product; informational portfolio management, not trading,
custody, or investment advice.

## Context and quality priorities

The platform combines user-owned financial history with external observations of differing
frequency, accuracy, licensing, and correction behavior. Top priorities are financial correctness,
tenant privacy, traceability, provider replaceability, operational simplicity, and transparent stale
data. Initial scale and budget are not yet known.

## Recommended deployment shape

```text
Browser (responsive React + TypeScript client)
         | versioned REST/OpenAPI; authenticated same-origin preferred
         v
API process (Python FastAPI + SQLAlchemy modular monolith) -------- Supabase Auth (OIDC; ADR-006)
         |                                      private Supabase Storage (tenant-scoped; ADR-006)
         +-- Supabase PostgreSQL (managed; transactional source of truth + durable jobs/outbox)
         ^
Worker process (same Python backend codebase; import/data/report jobs)
         |
Provider adapters (only approved/licensed sources; no provider assumed)
```

Initially deploy web as static assets, Python API and worker as separate roles from one backend
codebase, and one managed Supabase PostgreSQL database. Prefer a same-origin gateway/reverse proxy to reduce browser
cross-origin complexity. Managed infrastructure is Supabase (PostgreSQL, Auth, private Storage) per ADR-006;
production region/residency, IaC, and deployment environment remain undecided. Alembic is the schema
migration authority. Do not couple domain modules to cloud SDKs.

## Logical module boundaries

1. **Identity/access** — external principal mapping, policy enforcement, account lifecycle. No
   financial activity authority.
2. **Portfolio ledger** — user portfolios, transaction commands, audit/correction, cash and position
   projections, reconciliation.
3. **Instrument reference** — canonical identifiers/classifications and source identifier mapping.
4. **Market data** — price/NAV observations, source licensing metadata, quality/freshness and
   corrections; never changes user-entered transactions.
5. **Import** — file quarantine, provider parser/mapping, staging, validation, duplicate candidates,
   preview, acceptance, history.
6. **Analytics** — allocation/returns/benchmarks derived from ledger and sourced observations,
   methodology version and coverage.
7. **Watchlist/notification/reporting** — user settings, report artifacts and delivery lifecycle;
   out of first ledger slice.

Modules communicate through explicit application/domain contracts; only owning modules mutate their
data. They can share PostgreSQL and a deployment initially. Do not add network calls between modules.
The browser/backend boundary uses OpenAPI; generate or validate TypeScript client types from the
FastAPI schema.

## Financial data flow

```text
manual command / reviewed staged import / direct holding entry / direct cash movement
     -> validate identity, authorization, record shape
     -> persist editable source record + internal old/new/timestamp audit on edits
     -> apply explicitly chosen optional cash impact as a separate cash movement
     -> recalculate affected derived holdings and/or cash balance
     -> valuation joins with permitted, timestamped price/NAV and optional FX observations
     -> analytics records methodology/version, inputs and coverage
```

Version one is EGP-only, with monetary values to two decimal places. Negative cash is valid. An
investment transaction never changes cash automatically; manual entry and import both require an
explicit cash-impact choice. Direct assets/holdings and cash movements can be entered independently.
No cash reconciliation, settlement model, or trading restriction is imposed.

No valuation is valid without its as-of time and data-quality status. Missing data remains missing.
An import row is not posted until user acceptance, and any cash impact is a separate explicit choice.
Users may freely edit records. Every edit creates an internal old-value/new-value/timestamp audit
entry hidden from normal user views and triggers recalculation of affected projections.

## Data architecture

- Supabase-managed PostgreSQL is the relational source of truth. Use constraints and transactions for ownership,
  record identity, audit links, and state transitions. Alembic authors and applies all schema migrations.
- Monetary amounts use exact decimal EGP arithmetic to two decimal places. Quantities have their own
  scale. Never calculate with binary floats.
- Current investment transactions, cash movements, and direct holding entries are editable source
  records with internal before/after audit history. Holdings and cash summaries are derived from
  their respective records; no mandatory cross-reconciliation is performed.
- Keep market observations separate from transactions, and provider symbols separate from canonical
  instrument identity.
- Preserve source, effective/as-of and retrieval times, parser/provider version, and quality state.
- Recalculate derived holdings/balances when historical inputs are edited; verify against source
  records and internal audit history.
- Treat source-file payloads as sensitive. Store only if needed and permitted; encrypt, access-limit,
  expire, and audit downloads. Persist row-level provenance/outcome independently of file retention
  when permitted.
- Start without Redis or a time-series extension. Add only after measured evidence.

## Integration contracts

### Market data

Adapter responsibilities: discover/resolve provider identifiers, fetch observations/events, map to
canonical instruments, report coverage/freshness/errors, expose rights/retention policy metadata.
Contract tests validate normalization and corrections. Credentials are secret-managed. A source
cannot be enabled before legal and commercial review of storage, display, derived use, territory,
attribution, rate limits, retention, and redistribution terms.

### Brokerage/investment files

Provider parser interface accepts untrusted file bytes/stream plus context and returns staged
candidate rows with original row references, normalization confidence, warnings, and errors. It must
not persist ledger transactions. Mapping and parser versions are retained. No API scraping or
credential collection is assumed. PDF extraction remains out of scope.

### Identity

Supabase Auth is the selected OIDC identity provider (ADR-006): sign-in, session, and identity
management are platform-provided. Authorization remains application responsibility in FastAPI, which
validates Supabase-issued access tokens server-side on every request, background job, and export.
Data-processing, region/residency, subprocessors, MFA/recovery, breach process, availability, costs,
deletion/export, and migration remain production gates for legal and security review. Session model and
CSRF/CORS posture must be explicit before UI coding.

## API and security posture

- Versioned REST/JSON/OpenAPI at public application boundary. Mutations express domain commands,
  support idempotency for retries, and return stable validation/error codes.
- Every request, background job, and report/export must carry verified user/tenant context; never
  trust a client-supplied owner identifier.
- Validate input at boundaries, enforce file resource limits, quarantine uploads, and protect against
  formula/macro execution. Do not log file contents, credentials, full account data, or financial
  values unless a documented diagnostic need and redaction policy approve it.
- Enforce TLS, managed secrets, secure cookies/session controls, CSRF as applicable, restrictive
  CORS, dependency scanning, backup encryption, and least-privilege DB/object-storage roles.
- FastAPI must validate Supabase-issued access tokens; service-role keys and database credentials
  never reach the frontend. Uploaded investment statements are private by default: tenant-scoped
  buckets with no public URLs, access via server-minted signed URLs, and server-enforced content-type/
  size/owner filtering.
- Alembic is the sole schema migration authority; no parallel dashboard/platform migration source.
- Threat model: IDOR/cross-tenant leakage, malicious spreadsheets, duplicate replay, parser
  vulnerabilities, account takeover, export leakage, provider credential compromise, insider access,
  supply-chain compromise, and data-rights violations.
- Consider database row-level security as defense-in-depth only with connection-pooling/session
  context tests. It is not a substitute for application authorization.

## Background processing and cache

Imports and provider refreshes execute in bounded workers, not request handlers. Use durable
PostgreSQL-backed queue/outbox initially; the exact implementation is a bootstrap spike. Jobs are
at-least-once, versioned, idempotent, retriable with classification/backoff, observable, and manually
replayable. Database-backed jobs increase DB contention and require backlog/lease monitoring.

No shared cache initially. Add bounded caching for reference data after profiling; market data cache
keys must include source, instrument, currency, and freshness semantics. Never cache user data without
tenant-aware keys/authorization and invalidation tests.

## Reliability and observability

Track request latency/error rate, import batch state/age/rejections, duplicate rates, job backlog and
retries, source freshness/coverage/provider failures, DB saturation, auth failures, and export access.
Use correlation IDs across API and worker, structured redacted logs, health/readiness checks, alerts,
and on-call runbooks. Define RPO/RTO, backup retention, restore test cadence, and SLOs before launch.
Provider failure must not prevent ledger reads/writes using manually supplied/known data; stale values
must be clearly marked.

## Testing strategy

- Pure domain tests for two-decimal EGP arithmetic, record rules, audit capture, approved cost basis,
  corporate actions, and deterministic historical replay.
- Property/invariant tests for deterministic holdings/balance replay, optional cash impacts, edit
  audit capture, recalculation, and rebuild equivalence; do not require transaction/cash
  reconciliation.
- PostgreSQL integration tests for atomicity, constraints, concurrent imports, isolation, and any
  row-level security.
- Contract tests for OpenAPI, parser adapters, data-source adapters, and job payload versioning.
- End-to-end/browser tests for user journeys, access isolation, import preview/partial acceptance,
  accessibility and Arabic RTL.
- Security tests for tenant isolation/IDOR, malicious file limits, authorization on exports, and
  secret/log redaction. Fixtures must be synthetic or appropriately licensed.

## Deployment evolution

Start with a static TypeScript web artifact, Python API/worker roles, Supabase-managed PostgreSQL and private Storage, and
CI/CD in one selected cloud/region. Infrastructure as code and observability must be included at
production bootstrap, not improvised after launch. Split a module into a service only when measured
scaling/fault/ownership requirements justify distributed consistency and operational cost.

## Target repository map

See [`repository-structure.md`](repository-structure.md). This is a responsibility map, not empty
directory creation.

## Open decisions

See [`risk-register.md`](risk-register.md) and the “Core Business Rules” section of the feature spec.
Immediate gates include accounting policies, legal/privacy obligations, a market-data rights/source
decision, session model/CSRF/CORS posture (Supabase Auth selected per ADR-006), localization,
hosting/region and data residency, budget, scale, and SLO/recovery.
