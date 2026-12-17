# Borsa Portfolio

Borsa Portfolio is a proposed web platform for Egyptian individual investors to consolidate and
analyze portfolios across brokerages and investment providers. It is informational: the product is
not a broker, custodian, order-execution service, or investment-advice provider.

## Project status

**Foundation and specification only. Application implementation has not started.**

This project currently contains product and architecture documentation, the initialized Spec Kit
OpenCode integration, and a proposed development roadmap. No app dependencies, frontend components,
backend endpoints, application models, migrations, or external data providers are installed or
implemented.

## Start here

- [Project constitution](.specify/memory/constitution.md)
- [Product specification](specs/001-portfolio-foundation/spec.md)
- [Clarification report](specs/001-portfolio-foundation/clarification-report.md)
- [Implementation plan and initial roadmap](specs/001-portfolio-foundation/plan.md)
- [Architecture and target repository map](docs/architecture/architecture.md)
- [Architecture decision records](docs/architecture/decisions/)
- [Risk register](docs/architecture/risk-register.md)
- [Independent architecture review](docs/architecture/architecture-review.md)
- [Future development tasks](specs/001-portfolio-foundation/tasks.md)

## Important decision gates

Version one is EGP-only at two decimal places. Transactions, cash movements, and direct holdings are
independent; transaction cash impact is opt-in, negative cash is allowed, and edits are internally
audited with derived-state recalculation. No settlement, trading, or mandatory cash-reconciliation
rules apply. Cost basis, fees/tax, performance, valuation freshness, legal/privacy review,
identity/session policy, provider rights, production SLOs, and recovery targets remain open.

## Spec Kit

Spec Kit 1.5.0 is initialized with the OpenCode integration. Project commands are available in
`.opencode/commands/`. Run feature specification, clarification, planning, task generation, and
review as separate stages. The bundled `speckit` workflow includes an implementation step; do not
run it unless implementation is explicitly authorized.

## Proposed technical direction

A polyglot monorepo: React/TypeScript/Vite web client and Python FastAPI/SQLAlchemy/Alembic
modular-monolith backend, with Supabase-managed PostgreSQL as system of record, Supabase Auth for
identity, private Supabase Storage for uploads, and a Python worker role. OpenAPI is the
client/server contract. Nothing is implemented or dependency-pinned. See ADR-004, ADR-005, and
ADR-006 (Supabase managed infrastructure) for scope and trade-offs. No brokerage or market-data
vendor is assumed; cloud region, identity-assurance and data-residency details remain open.
