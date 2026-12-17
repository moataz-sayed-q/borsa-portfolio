# Borsa Portfolio Constitution

## Core Principles

### I. Financial Correctness and Auditability
Financial values MUST use decimal arithmetic with explicit currency and scale; binary
floating-point MUST NOT be used for monetary calculations. Investment transactions, cash movements,
and direct holding entries are independent source records. Users may edit records; changes MUST
retain internal old/new values and timestamp, and affected derived state MUST be recalculated.
Calculations MUST have documented, versioned rules and reproducible inputs. Unknown accounting
policy MUST remain an explicit decision, not an implicit implementation default.

### II. Secure, Private, User-Owned Data
Portfolio and transaction data MUST be tenant-scoped and inaccessible across users. Apply least
privilege, secure defaults, secret management, input validation, and auditable security events.
Collect only data needed for stated product functions, define retention and deletion behavior, and
never expose credentials or sensitive financial data in logs.

### III. Explicit Boundaries and Reversible Decisions
The initial system MUST favor a modular monolith with named domain boundaries and independent
provider/import adapters. External data sources MUST be accessed through replaceable interfaces.
Do not assume brokerage APIs, data availability, redistribution rights, or regulatory permissions.
Add infrastructure or abstraction only to address a documented need.

### IV. Data Provenance and Integrity
Every imported or externally sourced datum MUST retain its source, effective/as-of time, retrieval
time where applicable, and validation state. Imports MUST be reviewable before posting, idempotent
where possible, and preserve rejected/ambiguous rows with reasons. Persisted financial state MUST
be transactionally consistent and recoverable.

### V. Testable Contracts and Quality
Domain rules MUST be testable independently of UI, database, and provider integrations. Financial
calculations require deterministic examples, boundary cases, and property/invariant tests.
Provider adapters, import parsers, and externally visible contracts require contract or integration
tests. Tests MUST cover authorization boundaries and failure paths as well as happy paths.

### VI. Observable and Operable by Default
The product MUST provide structured, privacy-safe logs, actionable metrics, health signals, and
correlation across asynchronous work. Failures in imports or market-data refreshes MUST be visible
and recoverable; silent data loss or stale data presented as current is unacceptable.

## Product and Domain Constraints

- Version one supports EGP only with two decimal places for monetary values. Multi-currency support is
  deferred until conversion policy is specified.
- Cash impact from investment transactions MUST be an explicit user choice for manual entry and
  imports. Negative cash is allowed; cash reconciliation, trading restrictions, and settlement rules
  are not product requirements.
- Users may add holdings without corresponding transactions or cash movements. Internal edit audit
  details MUST NOT appear in normal user-facing views.
- Stocks, investment funds, and cash-like balances are distinct asset types. A fund NAV is not
  interchangeable with an EGX traded price.
- Market data must identify source, licensing/redistribution status, coverage, freshness, and
  corrections. No provider or free access is presumed.
- The product is an informational portfolio tool. It must not imply personalized investment advice,
  order execution, custody, or guaranteed prices/performance.
- Localization must account for Arabic and English, right-to-left layout, Egyptian formats, and
  relevant calendar/time-zone behavior; exact language defaults and policies remain product decisions.

## Development Workflow

- Product requirements, financial rules, non-functional targets, and accepted assumptions MUST be
  documented before implementation.
- Changes to domain behavior require updated specifications and regression tests. Material
  architecture changes require an ADR.
- CI MUST run formatting, static analysis, unit tests, and relevant integration/contract tests.
- Security-sensitive changes and changes to money movement, ledger semantics, or P&L calculations
  require review by a second qualified reviewer.
- Do not add a dependency, service, or data source without recording its purpose, operational cost,
  licensing/security implications, and a viable replacement or exit path.

## Governance

This constitution governs product specifications, architecture, code, and reviews. Amendments
require a documented rationale, impact assessment, semantic version increment, and review by the
product owner and technical owner. Every feature plan MUST include a constitution compliance check.
Any exception MUST be explicit, scoped, justified, approved, and time-bounded where practical.

**Version**: 1.2.0 | **Ratified**: TODO(owner-confirmed date) | **Last Amended**: 2026-12-13
