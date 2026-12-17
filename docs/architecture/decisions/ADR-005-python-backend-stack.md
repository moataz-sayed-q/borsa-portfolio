# ADR-005: Use Python for the Backend; Keep the Web Client in TypeScript

- **Status**: Accepted provisionally — project owner approved 2026-12-12; revisit only if stated triggers occur
- **Date**: 2026-12-12

## Context

Borsa Portfolio is an authenticated financial application with a transaction ledger, precise
calculations, CSV/XLSX ingestion, external market-data adapters, and analytical workloads. The project
owner has intermediate Python experience and FastAPI fundamentals. A TypeScript/React web client is
still proposed; the backend choice does not require the frontend to use Python.

The key choice is between:

1. **Python + FastAPI + SQLAlchemy + PostgreSQL**, or
2. **TypeScript + Fastify + PostgreSQL**.

PostgreSQL, modular-monolith boundaries, external adapter abstractions, and the financial integrity
requirements remain unchanged whichever application language is selected.

## Decision

**Recommend Python + FastAPI + SQLAlchemy + PostgreSQL for the backend**, with the React/Vite
frontend remaining TypeScript. Use OpenAPI as the backend/frontend contract and generate or validate
the TypeScript client types from that contract rather than duplicating API types manually.

Keep financial rules in framework-independent Python domain modules. Use `decimal.Decimal` and
PostgreSQL `NUMERIC` (or an explicitly justified integer-minor-unit representation); reject float
inputs at domain boundaries. Start with explicit SQLAlchemy transaction/session scopes and a simple
worker process. Do not select a broker, queue, or analytics dependency in this ADR.

This is a recommendation based on product workload and confirmed owner experience, not a claim that
Python is inherently more financially correct. Correctness depends on representation, invariants,
policy, and tests in either language.

## Comparative assessment

| Concern | Python + FastAPI + SQLAlchemy | TypeScript + Fastify | Borsa Portfolio assessment |
|---|---|---|---|
| Financial arithmetic | `decimal.Decimal` is in the standard library; SQLAlchemy maps `NUMERIC` to `Decimal` when configured correctly. Float conversion and mixed arithmetic remain hazards. | JavaScript `number` is binary floating point; must consistently use a decimal library or integer units and guard PostgreSQL numeric strings. TypeScript types do not enforce runtime arithmetic. | Both can be safe. Python has a more direct standard-library decimal path; strict conventions and tests are mandatory either way. |
| Transaction ledger | Mature SQLAlchemy transaction/session and unit-of-work patterns; explicit commit/rollback boundaries are familiar and well-supported. ORM identity map/lazy loading can obscure I/O or transaction ownership if misused. | Fastify is intentionally small; database transaction semantics are supplied by selected driver/query layer. Strong compile-time types, but conventions must be assembled and enforced. | SQLAlchemy gives a productive, established persistence boundary for a ledger-heavy modular monolith. Keep transactions explicit and domain policy out of ORM entities. |
| CSV/XLSX import | Strong ecosystem for CSV and spreadsheet parsing; `openpyxl` supports controlled row-wise reads. Pandas is convenient but can coerce values and is unsafe as an implicit source of financial precision. | Good CSV libraries and capable XLSX packages exist; JavaScript parsing can be streamed, but spreadsheet-specific ecosystem and typed normalization need deliberate selection. | Python modestly favored for provider-specific parsing and data-cleaning workload. Use row-level provenance, strict parsing, bounded files, and never rely on spreadsheet formula results or inferred floats. |
| Market-data ingestion | Strong HTTP/data ecosystem; synchronous and asynchronous clients available. Python numeric/data tools can help adapters but must preserve exact decimals and source provenance. | Strong HTTP and streaming support; one language across frontend/backend and good typed client contracts. | Close. Provider-neutral adapters and licensing controls matter more than language. Python is sufficient for polling and scheduled ingestion. |
| Background processing | Mature task-queue choices, but common options can introduce Redis/RabbitMQ and operational overhead. FastAPI background tasks are not a durable job system. | Durable queue options are available; popular queue choices also often introduce Redis. PostgreSQL-backed options exist. | Tie. Keep worker separate from API process; choose durable queue/outbox after a reliability spike. Do not confuse FastAPI background tasks with persistence. |
| Analytics | Broad scientific/data ecosystem. NumPy/pandas often use floating-point representations, so they must not silently become the ledger/P&L arithmetic engine. | Strong general-purpose data tooling, but narrower traditional scientific-computing ecosystem. SQL and explicit decimal domain code remain available. | Python advantage for future analytical experimentation, with strict separation between exploratory numeric tooling and authoritative calculations. |
| Testing | `pytest` ecosystem is mature; parametrized and property-based tests are productive. SQLAlchemy/PostgreSQL integration can be tested directly. | Type checking catches many structural errors; Vitest and property-based libraries are capable. Runtime validation is still required. | Both strong. Python pairs well with readable financial test vectors and property tests; TS has compile-time benefits. |
| Maintainability | Owner already has intermediate Python/FastAPI familiarity, reducing learning and review costs. Python is dynamically typed; use type checking, explicit schemas, and narrow module contracts. | TypeScript offers compile-time checking and unifies backend/frontend language. The owner’s backend TypeScript experience is not established; Fastify provides fewer conventions by default. | Python has a demonstrated productivity advantage for this owner. TypeScript has a long-term language-unification advantage. |
| Developer productivity | FastAPI/Pydantic and Python familiarity enable a short path to useful domain and parser tests. SQLAlchemy is well-established but requires disciplined sessions and migrations later. | Strong editor support and shared types; may reduce contract drift but requires selecting and integrating validation, database, decimal, and worker conventions. | Python favored for initial delivery based on known owner experience, not generic popularity. |
| Deployment/operations | Separate Python backend runtime/image from TypeScript web artifact; supported container deployment is straightforward. Dependency/build toolchains differ. | A single language/runtime family across app packages may simplify developer tooling and hiring. | TS is simpler for language uniformity; Python’s extra runtime is acceptable in a web + worker deployment. No current requirement mandates one runtime. |

## Trade-offs and constraints

### Benefits of the recommendation

- Applies the project owner's existing Python and FastAPI knowledge directly to the highest-risk
  server-side work.
- Provides exact decimal arithmetic in the standard library and a mature relational unit-of-work
  option for transaction processing.
- Fits provider-specific file normalization and future analytical work without requiring a
  TypeScript server for parity with the browser.
- Avoids treating static TypeScript types as a substitute for runtime validation or decimal arithmetic.

### Costs and mitigations

- **Two languages**: TypeScript in the browser and Python on the server. Mitigate with OpenAPI as the
  single HTTP contract, generated/validated TS client types, shared contract checks in CI, and no
  duplicated business rules.
- **Dynamic typing**: Add static type checking, explicit Pydantic boundary schemas, narrow domain
  interfaces, and tests for money/event invariants. Runtime schemas do not replace domain validation.
- **Decimal hazards remain**: Never construct `Decimal` from a binary float; parse strings/integers,
  define quantization and rounding policy, reject non-finite values, and test PostgreSQL round trips.
- **ORM hazards**: Scope sessions to one request/job unit of work, keep commit ownership explicit,
  avoid hidden lazy I/O, and test rollback, concurrency, uniqueness, and isolation with PostgreSQL.
- **Analytics library hazards**: Pandas/NumPy are not authoritative money engines. Convert only
  validated inputs under explicit precision rules or keep financial calculations in Decimal/SQL.
- **Worker durability**: FastAPI in-process background tasks are not durable. Use a separate worker
  and decide on a database-backed outbox or queue only after evaluating retry, operations, and
  workload needs.

## Why not TypeScript + Fastify

TypeScript + Fastify remains a sound choice and may be preferable if one-language full-stack
development, an established TypeScript team, or compile-time contract sharing is the dominant
constraint. It is not rejected for performance or correctness reasons. For this project, it adds
backend toolchain decisions (exact decimal library, persistence/transaction conventions, durable
worker approach) while the owner has known Python/FastAPI familiarity and the backend has substantial
import/analytics responsibilities.

## Implementation constraints if approved

1. Use exact decimal values end-to-end; no `float`/`double` conversion for quantity, price, fees,
   cash, or P&L.
2. Define currency and quantity scales, quantization, rounding, and overflow behavior as product
   decisions before implementing calculations.
3. Keep ORM persistence objects separate from financial policy; accepted activity remains
   authoritative and derived holdings are reproducible.
4. Treat API input, CSV/XLSX cells, and provider responses as untrusted; normalize locale-specific
   text only at explicitly defined boundaries.
5. Generate/validate TypeScript API types from FastAPI's OpenAPI output; do not create two hand-edited
   contract definitions.
6. Run API and worker from the same backend package/image initially; no microservices are implied.
7. Benchmark before adding pandas/NumPy to calculation paths, async database complexity, a cache, or a
   queue broker.

## Revisit when

Reassess if the owner/team changes, the frontend/backend must be one deployable/runtime artifact,
TypeScript expertise becomes stronger than Python expertise, workload measurements reveal a specific
runtime bottleneck, or the organization establishes a language standard. Any reversal must preserve
the same financial, security, and adapter contracts.
