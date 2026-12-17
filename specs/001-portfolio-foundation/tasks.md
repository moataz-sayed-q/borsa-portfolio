# Tasks: Borsa Portfolio Product Foundation

**Input**: Product/design documents in `specs/001-portfolio-foundation/`

**Prerequisites**: `spec.md`, `plan.md`, `research.md`, `data-model.md`, and
`quickstart.md`

**Scope guard**: These are proposed future development tasks, not work performed in this foundation.
No task below authorizes silent accounting assumptions. Resolve listed owner gates before implementing
affected behavior. Do not invoke `/speckit.implement` until an explicit implementation request.

## Phase 1: Product and compliance gates

**Purpose**: Resolve decisions that materially affect financial correctness, product claims, or
lawful processing.

- [ ] T001 [P] Product owner approves MVP scope, personas, language defaults, and first-release
  exclusions; record decisions in `specs/001-portfolio-foundation/spec.md`.
- [ ] T002 Product/finance approve event ordering and quantity semantics needed by the first slice;
  record EGP-only, two-decimal monetary precision, independent cash movements, optional cash impact,
  negative cash, direct holdings, free edits, and audit/recalculation behavior in the specification.
  Keep cost basis, fees/tax, FX, performance, and corporate-action policies gated only for dependent
  outputs.
- [ ] T003 [P] Local qualified counsel reviews product classification, privacy, consent, data
  residency/cross-border processing, retention/deletion, and market-data rights; record findings in
  `docs/architecture/risk-register.md`.
- [ ] T004 [P] Product and security select MFA/session/account-recovery and support-access requirements
  for the Supabase Auth selection (ADR-006); update the security decision record and product spec.
- [ ] T005 [P] Product/operations define forecast scale, API/import freshness targets, SLO, RPO/RTO,
  backup retention, restore cadence, and initial operating budget; update plan and operations docs.
- [ ] T006 Product selects first provider/import source only after authorized sample statements,
  instrument coverage, commercial terms, and use/retention rights are verified; document evidence
  without assuming API access.

**Gate**: The first slice follows the confirmed product rules and needs only remaining event
ordering/quantity semantics. Cost basis, FX, and performance block only dependent outputs. T003 and
T006 block third-party data display; T004 and T005 block production launch.

## Phase 2: Repository and delivery bootstrap

**Purpose**: Create a reproducible development baseline without shipping domain behavior.

- [ ] T007 Initialize the approved Python/TypeScript monorepo structure from
  `docs/architecture/repository-structure.md`; create only directories with owned files.
- [ ] T008 [P] Pin supported Python and Node.js versions and package managers; record
  runtime/dependency update policy.
- [ ] T009 Configure format, lint, type-check, secret/dependency scanning, and CI quality gates.
- [ ] T010 [P] Configure a local PostgreSQL development/test environment and document configuration
  without committing secrets (Alembic migrations against Supabase-managed PostgreSQL; ADR-006).
- [ ] T011 Establish privacy-safe structured logging, correlation IDs, health checks, and a minimal
  runbook baseline.
- [ ] T012 Add synthetic-only fixture and test data policy; prohibit production statements/secrets
  in source control.
- [ ] T013 Decide and document SQL access layer and durable job/outbox approach after a small
  benchmark/reliability spike; avoid adding Redis or another service without measured need.

## Phase 3: Ledger correctness vertical slice (Priority: P1)

**Goal**: Prove a user can enter/edit a transaction, optionally select its separate cash impact,
replay holdings, and view a simple portfolio summary; also allow direct holding and cash records.

**Independent Test**: Use synthetic records to test input → validation → persistence → replay →
holdings/cash summary, then edit a historical record and verify recalculation and internal audit.
Test transaction-only, cash-impact-selected, direct-holding, and direct-cash paths independently.

- [ ] T014 Define deterministic record ordering and quantity representation; record golden vectors.
  Use the confirmed EGP two-decimal rule. Do not add settlement, oversell, overdraft, or cash
  reconciliation restrictions.
- [ ] T015 Define transaction identity, idempotency, and persistence/replay semantics.
- [ ] T016 Implement manual transaction input with an explicit yes/no cash-impact choice, accept
  normalized imported rows with an explicit per-transaction yes/no choice, support direct
  asset/holding/cash entry, and allow free edits with internal before/after/timestamp audit and
  projection recalculation in the Python backend. Full CSV/XLSX parser pipeline remains in Phase 5.
- [ ] T017 [P] Add pytest unit/property tests for two-decimal EGP values, validation, replay,
  optional cash impact, negative cash, direct holdings, audit capture, and edit recalculation.
- [ ] T018 Add PostgreSQL/API integration tests for persistence, edit audit, projection
  recalculation, manual/import cash-impact choices, tenant-scoped access, and keeping audit details
  out of normal response views.
- [ ] T019 Verify the golden-vector summary end to end; show holdings and EGP cash independently.
  Exclude valuation, average cost, and P&L.

## Phase 4: Portfolio valuation and manual activity (Priority: P1)

**Goal**: Allow users to manage portfolios and review holdings/cash using explicitly timestamped
observations.

- [ ] T020 Define canonical instrument identity and user portfolio/currency lifecycle.
- [ ] T021 Implement user-authorized portfolio and transaction workflows with audit and replay.
- [ ] T022 Implement valuation using permitted observations, explicit as-of time, freshness state,
  and missing-price behavior.
- [ ] T023 Add end-to-end tests for portfolio creation, event entry, valuation, and cross-user denial.

## Phase 5: Safe CSV/XLSX import (Priority: P2)

**Goal**: Stage and review statement rows before any accepted transaction is posted.

- [ ] T024 Obtain authorized representative sample files and define first provider/format mapping.
- [ ] T025 Define parser-versioning, source-row provenance, duplicate confidence, partial acceptance,
  file retention, and user correction semantics.
- [ ] T026 Implement quarantined upload to private Supabase Storage and bounded asynchronous
  parsing with malicious-file protections.
- [ ] T027 Implement staged preview/validation/acceptance and idempotent posting without silent
  mutation.
- [ ] T028 Add parser contract and adversarial resource-limit tests with synthetic/authorized
  fixtures.

## Phase 6: Market data and analytics (Priority: P2)

**Goal**: Display permitted, sourced market observations and only approved reproducible analytics.

- [ ] T029 Verify provider licensing, coverage, correction, rate, attribution, retention, and display
  rights before enabling an adapter.
- [ ] T030 Implement canonical market observation contracts and a single contract-tested adapter.
- [ ] T031 Approve and version valuation, performance, benchmark, sector, and risk methodologies.
- [ ] T032 Implement analytics with data coverage/freshness disclosure and independent reference tests.
- [ ] T033 Validate corporate actions and historical restatement behavior before publishing
  historical returns.

## Phase 7: Launch hardening and later product capabilities

- [ ] T034 Complete threat model, security review, tenant isolation testing, and incident runbooks.
- [ ] T035 Validate Arabic/English, RTL/LTR, keyboard access, number formatting, and responsive
  presentation with target users.
- [ ] T036 Complete backup restore and disaster-recovery drills against approved RPO/RTO.
- [ ] T037 Add watchlists, alerts, reports, and exports only under separately approved feature specs.
- [ ] T038 Reassess architecture against measured load before adding cache, specialized time-series
  storage, or independently deployed services.

## Dependencies and execution

- Product/legal/data gates T001-T006 precede any ambiguous financial behavior and any real provider.
- Bootstrap T007-T013 can proceed in parallel after tool/runtime and security policies are approved.
- Ledger P1 depends on bootstrap and deterministic record-order/quantity semantics. The confirmed
  currency, cash independence, direct holdings, and edit/audit rules apply. Portfolio views depend on
  correct recalculation, not cash reconciliation.
- Import and market-data work depend on legal/sample/source decisions; they can proceed in parallel
  once their own gates pass.
- Import review must capture an explicit cash-impact choice for every imported investment
  transaction; it must not infer cash movement from the statement.
- Launch hardening follows working slices and approved operational/security targets.

## Foundation completion checkpoint

This foundation is complete as documentation only. All tasks above remain unchecked. No application
runtime, API endpoint, UI component, model, or migration was created here.
