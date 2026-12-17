# Foundation Quickstart

This repository currently contains planning artifacts only; application development has not begun.
No package manager, runtime, database, dependency, or migration is installed/created by this
foundation.

## Current environment

- GitHub Spec Kit CLI: 1.5.0.
- Spec Kit OpenCode integration: installed and active.
- Feature workspace: `specs/001-portfolio-foundation/`.
- Constitution: `.specify/memory/constitution.md`.
- No Git repository was present at inspection.
- Managed infrastructure: Supabase (PostgreSQL, Auth, private Storage) per ADR-006; Alembic authors
  and applies migrations.

## Proposed developer setup (after owner approval and first implementation milestone)

1. Pin supported Python and Node.js versions and their package managers.
2. Create a polyglot monorepo with a Python FastAPI/SQLAlchemy/Alembic backend and a
   React/TypeScript/Vite web client; generate or validate the TypeScript API client from OpenAPI.
3. Provision Supabase-managed PostgreSQL (with Alembic migrations) for development and production;
   local development may use containerized PostgreSQL; production region/residency remain undecided.
4. Add a synthetic-only fixture corpus and automated quality checks before domain implementation.
5. Resolve the financial policy decisions and identity/provider data-rights review before coding
   affected behavior.

## First vertical slice

The first slice is manual/import transaction input → validation → persistence → ledger replay →
holdings calculation → portfolio summary. Cash impact is an explicit optional choice; direct holdings
and cash entries are independent. Users may edit records; internal before/after/timestamp audit is
hidden from normal views, and historical edits recalculate derived state. Use EGP to two decimals,
allow negative cash, and do not impose settlement, trading, or cash-reconciliation rules. Verify with
synthetic golden vectors and PostgreSQL integration tests. Exclude average cost, market valuation,
and P&L.

## Spec Kit workflow

OpenCode project commands are under `.opencode/commands/` and include
`speckit.constitution`, `speckit.specify`, `speckit.clarify`, `speckit.plan`, `speckit.tasks`,
`speckit.checklist`, `speckit.analyze`, and `speckit.implement`. The bundled `speckit` workflow
includes implementation; do not run it for this documentation-only foundation. For the next product
feature, create a separate feature spec and complete clarification, planning, task generation, and
review gates before invoking implementation.

## Verification boundary

There is no application build or test command yet. Verify documentation links, Spec Kit feature
path resolution, required artifacts, unresolved-decision markers, and that no application source,
endpoint, migration, or dependency was introduced.
