# Implementation Plan: Borsa Portfolio Product Foundation

**Branch**: `001-portfolio-foundation` | **Date**: 2026-12-12 | **Spec**: [spec.md](spec.md)

**Input**: Product vision supplied by project owner; this feature establishes documentation and a
roadmap only.

## Summary

Establish an auditable, privacy-conscious foundation for an Egyptian retail-investor portfolio
platform. Use a Python + FastAPI + SQLAlchemy + Alembic modular-monolith backend, React/TypeScript/Vite
web client, Supabase-managed PostgreSQL (with Alembic migrations) as source of truth, Supabase Auth for
identity, private Supabase Storage for uploads, and a separate worker role using the same backend
codebase. Use OpenAPI as the API contract. Keep broker/file and market-data integrations behind
adapters. Treat
activity as authoritative and positions/analytics as reproducible projections. Defer implementation
until financial policies, legal/data rights, identity, and release quality targets are approved.

## Technical Context

**Language/Version**: Python backend and TypeScript frontend; supported releases selected and pinned
at implementation time.

**Primary Dependencies**: React + Vite (web), FastAPI + SQLAlchemy + Alembic (API/persistence/migrations), OpenAPI (HTTP
contract), Supabase-managed PostgreSQL with Supabase Auth and private Storage (ADR-006); durable job
mechanism requires a short implementation spike.

**Storage**: Supabase-managed PostgreSQL for transactional state; tenant-scoped private Supabase
Storage for quarantined import files if legally/contractually permitted. No cache initially.

**Testing**: pytest backend unit/integration and property/invariant tests; PostgreSQL integration
tests; Playwright browser journeys; OpenAPI and adapter contract tests. Final versions selected at
bootstrap.

**Target Platform**: Responsive web client and Linux-hosted API/worker; managed infrastructure
(Supabase) is selected per ADR-006; exact production region/residency and deployment environment
remain owner decisions.

**Project Type**: Polyglot monorepo: Python backend/worker and TypeScript web client, with OpenAPI
contracts and shared test workflows.

**Performance Goals**: NEEDS DECISION; collect expected users/data volumes and agree latency,
throughput, freshness, and recovery objectives before production.

**Constraints**: No assumed provider APIs, free market data, rights, real-time feeds, or user scale.
No application features, endpoints, migrations, or dependencies are part of this foundation.

**Scale/Scope**: Individual Egyptian investors; multiple portfolios; EGX securities and Egyptian
funds; staged asset-class expansion. Capacity boundaries are not yet defined.

## Constitution Check

### Before research

- Financial correctness: pass with gating condition; exact decimals, traceable history, explicit
  unresolved rules required.
- Privacy/security: pass with gating condition; tenant isolation and legal/identity decisions remain
  release prerequisites.
- Explicit boundaries: pass; modular monolith and provider/parser adapters recommended.
- Data provenance: pass; sources and effective/retrieval timestamps retained by design.
- Testability: pass; deterministic calculations, invariants, adapter contracts, and auth tests planned.
- Operability: pass with gating condition; SLOs, monitoring, backup, and restore plan must be set
  before production.

No principle is waived. Unknowns are recorded; no feature behavior is being implemented.

### After research/design

The proposed design remains consistent: one transactional database, no speculative services or
cache, external adapter boundaries, append/correct financial activity, and explicit owner decision
gates. Recheck after cost-basis/cash lifecycle policy, provider contract, identity, and hosting
decisions. Those are implementation gates, not grounds to invent defaults.

## Architecture Summary

Detailed architecture and repository map: [../../docs/architecture/architecture.md](../../docs/architecture/architecture.md).
ADRs: [../../docs/architecture/decisions/](../../docs/architecture/decisions/).

### Proposed repository structure (target; not created as empty folders)

```text
apps/
  web/                         # React/Vite/TypeScript browser app
  api/                         # FastAPI/SQLAlchemy modular monolith
  worker/                      # Python async job entrypoint; same backend domain
backend/
  domain/                      # financial rules and application use cases
  persistence/                 # SQLAlchemy/PostgreSQL access and Alembic migrations
  imports/                     # canonical staged import and parser interfaces
  market_data/                 # canonical observations and provider interfaces
packages/
  openapi-client/              # generated/validated TypeScript API client types
tests/
  backend/                     # pytest DB, job, and adapter boundaries
  e2e/                         # authenticated user journeys
infra/                         # deployment and local development automation
docs/
  architecture/                # architecture, ADRs, risks, review
specs/                         # product feature specifications and plans
.specify/                      # Spec Kit project memory, scripts, templates, commands
```

Create only directories when they have owned content. The application tree above is a target
responsibility map, not a request to create placeholder directories.

**Structure Decision**: A polyglot monorepo keeps product contracts and release work coordinated
while respecting Python backend and TypeScript frontend toolchains. Keep web, API, and worker
independently buildable; generate the TypeScript API client from OpenAPI. Avoid package-per-domain
proliferation until genuine reuse or ownership emerges.

## Delivery Sequence

1. **Owner decisions / product gate**: approve first-release scope, financial policy, legal/privacy
   review, identity, language/currency policy, provider rights, and measurable service objectives.
2. **Bootstrap gate**: initialize the approved Python/TypeScript monorepo, CI, secret handling,
   developer workflow, and Supabase integration harness (managed PostgreSQL, Auth, private Storage,
   Alembic migrations); no domain features yet.
3. **Ledger vertical slice**: after policy approval, implement manual transaction input → validation
   → persistence → deterministic ledger replay → holdings quantity → cash/positions summary.
   Exclude valuation, average cost, and P&L until their rules and price inputs are approved. See
   `tasks.md` and ADR-005.
4. **Portfolio views**: build portfolio/holdings/cash and valuation using explicitly sourced data.
5. **Safe CSV/XLSX import**: provider-agnostic staging, preview, row correction, duplicates, and
   transactional acceptance; start with one provider only after real statement samples and rights.
6. **Market observations and analytics**: licensed source, freshness policy, corporate-action
   behavior, approved performance methodology, then reporting/alerts.
7. **Release hardening**: identity/MFA, threat model, accessibility/localization, backup restore,
   operational dashboards, and production SLO validation.

## Complexity Tracking

No constitution violations.

| Choice with cost | Why justified | Simpler alternative and why not selected |
|---|---|---|
| Monorepo with separate web/API/worker artifacts | Shares contracts and domain rules while retaining deployment flexibility | Single combined package risks UI/runtime coupling; split repositories add versioning friction without independent teams |
| Durable async worker role | Large file parsing and refresh/report jobs must not block requests | In-process jobs are lost on restart and can starve API; a separate microservice/queue cluster is premature |
| Event/correction audit for financial activity | Needed to explain/rebuild positions and defend against silent edits | Mutable balance/position CRUD cannot reliably reconstruct or audit history |
