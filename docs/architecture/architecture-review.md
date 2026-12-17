# Independent Architecture Review

**Reviewer stance**: Critical staff-level review of the proposed baseline
**Date**: 2026-12-12
**Verdict**: **Approve for foundation and discovery; not approved for production implementation until the blocking decisions below are resolved.**

## Findings and revisions incorporated

### 1. Do not overbuild microservices

The initial data and policies are tightly coupled and transaction-heavy; no scale or team evidence
supports microservices. Keep one modular monolith and avoid service-to-service networking. A worker
process is an operational role, not a new business service. **Retained/reaffirmed.**

### 2. Do not mistake an event ledger for settled accounting policy

Replaying editable source records supports derived holdings, but does not decide FIFO versus average
cost, fee/tax handling, or corporate-action calculations. The product requires internal
before/after/timestamp audit and recalculation after edits. Cash movements remain independent and
optional. EGP-only, two-decimal money is resolved; settlement, trading restrictions, and mandatory
cash reconciliation are explicitly excluded. **Revised: preserve audit/recalculation without
imposing trading-ledger rules.**

### 3. Avoid floating-point and ambiguous valuation semantics

Money, quantity precision, fund NAV, traded price, stale data, and performance cash flows can each
introduce materially different answers. EGP two-decimal money is resolved; quantity precision,
valuation and performance policies remain open. The design retains source/time/methodology
provenance and avoids false SLO promises.

### 4. Provider abstraction must not launder licensing risk

An adapter layer does not grant a right to store, display, derive, or redistribute observations.
Provider diligence and rights metadata must gate ingestion; absence of a provider means data is
unavailable rather than invented. **Added as a legal/procurement gate.**

### 5. Import preview alone is not safe

Parser version, original row reference, idempotency, conservative duplicate assessment, quarantine,
partial accept/reject states, retention, upload limits, and retries are all needed. File names,
checksums, and extracted values can themselves be sensitive. **Expanded import and security
boundaries; PDF deferred.**

### 6. Tenant isolation applies beyond HTTP

Async jobs, exports, storage object keys, logs, support access, and report downloads are common
cross-tenant leak paths. Authorization must be tested at every boundary. RLS is not a shortcut and
requires pool/session tests. **Added explicit threat surfaces and test requirements.**

### 7. PostgreSQL and background queue are not free of bottlenecks

A shared DB-backed job queue simplifies infrastructure but can contend with portfolio writes.
Monitor backlog/locks/latency and compare a proven queue library during bootstrap; migrate only from
measurements. No Redis or time-series database by default. **Added a spike and operational caveat.**

### 8. Framework recommendation is owner-approved provisionally

ADR-005 now records Python/FastAPI/SQLAlchemy for the backend, with React/Vite/TypeScript for the
client and OpenAPI as the boundary contract. This is based on the owner's Python experience and
backend workload, not a universal framework ranking. Revisit only on the ADR's stated triggers. No
code/dependencies are installed. ADR-006 similarly records Supabase as the selected managed
infrastructure (PostgreSQL, Auth, private Storage) with Alembic as the migration authority; FastAPI
remains the primary application backend.

## Blocking questions / production gates

- Deterministic record ordering and quantity precision; cost basis, fees/tax, and corporate-action
  calculation policy.
- Local legal assessment and data-source contracts/rights.
- Identity/session: Supabase Auth selected (ADR-006); remaining gates are MFA requirements, account recovery, session/CSRF posture, retention, deletion, and support access policies.
- Hosting region, data residency, backup/restore objectives, SLOs, scale, and budget.
- Real instrument coverage, provider statement samples, and language/currency defaults.

## Final assessment

The foundation is proportionate and evolvable if teams preserve its gates. The greatest risk is
shipping plausible-looking but financially inconsistent numbers, not API throughput. The first
implementation milestone must be a policy-approved, independently testable ledger slice, not a
dashboard or provider integration.
