# Proposed Repository Structure

Monorepo recommendation: the product begins with one team and shared financial rules/contracts. Keep
build/deploy targets independent, but do not create one package per domain prematurely.

```text
.
├── .opencode/commands/       # Installed Spec Kit OpenCode commands
├── .specify/                 # Spec Kit scripts, templates, memory, workflow settings
├── apps/
│   ├── web/                   # React/Vite/TypeScript browser app; Arabic/English, RTL/LTR
│   ├── api/                   # FastAPI HTTP composition and versioned REST/OpenAPI boundary
│   └── worker/                # Python job entrypoint; shares backend domain with API
├── backend/
│   ├── domain/                # Ledger, instrument, and portfolio use cases/rules
│   ├── persistence/           # SQLAlchemy/PostgreSQL access and Alembic migrations
│   ├── imports/               # Staging, normalization contracts, provider parsers
│   └── market_data/           # Observation contracts, source adapters, rights metadata
├── packages/
│   └── openapi-client/        # Generated/validated TypeScript API client types
├── tests/
│   ├── integration/           # Database, worker, adapter, and authorization boundaries
│   └── e2e/                   # Browser journeys and accessibility/security checks
├── infra/                     # IaC, deployment definitions, local services, Supabase project config, runbooks
├── docs/
│   └── architecture/          # Architecture, ADRs, risk register, architecture review
└── specs/
    └── 001-portfolio-foundation/  # Spec Kit feature definition and plan artifacts
```

Directories are created only when they contain owned files. Avoid generic `shared/` dumps,
cross-domain direct database access, and premature split into independently deployed services.

## Ownership / dependency direction

- `apps/*` compose and expose runtime boundaries; Python domain behavior stays in `backend/domain`.
- `backend/domain` depends on domain-language types and interfaces, not HTTP frameworks, SQL
  drivers, providers, or UI.
- `backend/persistence`, `backend/imports`, and `backend/market_data` implement ports needed by
  domain/application modules.
- OpenAPI describes the public API boundary; generated TypeScript client types are not a place for
  business logic.
- Web consumes public contracts, never the database or internal domain storage structures.
- Worker and API invoke the same application services and authorization rules.
- Managed infrastructure is Supabase (PostgreSQL, Auth, private Storage) per ADR-006; Alembic authors and applies migrations against Supabase-managed PostgreSQL, and no parallel dashboard/platform migration source is permitted.
- Tests can use synthetic data; no actual statements or secrets in version control.
