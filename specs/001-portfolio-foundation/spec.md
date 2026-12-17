# Feature Specification: Borsa Portfolio Product Foundation

**Feature Branch**: `001-portfolio-foundation`
**Created**: 2026-12-12
**Status**: Foundation baseline; product decisions pending
**Input**: Establish the product and technical foundation for a web portfolio-management platform for Egyptian investors; no application implementation.

## Status and Interpretation

This Spec Kit feature records the product baseline and implementation roadmap. The user-provided
vision and capabilities are confirmed scope intent. Technology selections in the plan are
recommended decisions, not pre-existing constraints. Requirements marked **NEEDS DECISION** are not
to be implemented as implicit policy until an accountable product/business owner resolves them.

## User Scenarios & Testing

### User Story 1 - Understand a consolidated portfolio (Priority: P1)

As an Egyptian individual investor holding assets at one or more providers, I want to record and
review multiple portfolios and their holdings, cash, valuation, and performance in one place, so I
can understand my investments without treating the platform as a broker or custodian.

**Why this priority**: Consolidated, trustworthy portfolio state is the core user value and the
foundation for every later analytics or import capability.

**Independent Test**: With a controlled set of user-entered transactions and explicitly supplied
prices, verify positions, cash, and valuation against independently calculated expected results.

**Acceptance Scenarios**:
1. **Given** an authenticated user with no portfolios, **When** they create a portfolio, **Then**
   it is private to that user and can be selected independently of other portfolios.
2. **Given** a portfolio with recorded activity and an available price with source and as-of time,
   **When** the portfolio is viewed, **Then** holdings and valuations identify their valuation time
   and distinguish missing/stale data from a current observation.
3. **Given** a user requests a portfolio summary, **When** activity includes deposits, buys, sells,
   fees, dividends, or withdrawals, **Then** each displayed balance/return follows documented
   calculation policy and can be reconciled to activity.

### User Story 2 - Record and correct investment activity (Priority: P1)

As an investor, I want to record trades and cash flows and review transaction history, so that
portfolio positions and cash can be reconstructed and corrections do not erase the audit trail.

**Independent Test**: Enter or import a transaction with cash impact explicitly off and on, verify
that cash changes only when selected, edit a historical transaction, and verify replayed holdings and
the internal audit record.

**Acceptance Scenarios**:
1. **Given** a user manually records or imports a buy or sell, **When** they choose whether it affects
   cash, **Then** the investment transaction is stored independently and a cash movement is recorded
   only when explicitly selected.
2. **Given** a user adds an asset and holding directly, **When** they save it, **Then** the holding
   exists without requiring an investment transaction or cash movement.
3. **Given** a user edits an existing transaction or holding, **When** the change is saved, **Then**
   the current record reflects the edit, an internal audit entry stores old value, new value, and
   timestamp, and affected derived holdings/balances are recalculated.
4. **Given** an audit entry exists, **When** the user views normal portfolio activity, **Then** audit
   details are not exposed in the normal user-facing interface.

### User Story 3 - Import provider activity safely (Priority: P2)

As an investor with a brokerage or investment-provider statement, I want to upload a supported
transaction file, inspect normalized rows, resolve issues, and selectively accept valid rows, so
that provider-specific formats do not silently corrupt my portfolio.

**Independent Test**: Process representative valid, malformed, duplicate, and ambiguous statement
rows through preview and acceptance; verify accepted rows, rejected reasons, repeat-upload behavior,
and import history.

**Acceptance Scenarios**:
1. **Given** a supported CSV or XLSX file, **When** it is uploaded, **Then** the system identifies
   the parser/provider or requests mapping and displays normalized rows and validation warnings
   before posting.
2. **Given** a file contains valid and invalid rows, **When** the user confirms an allowed partial
   import, **Then** valid rows can be accepted without losing rejected rows or their reasons.
3. **Given** a file or row is submitted again, **When** duplicate detection runs, **Then** likely
   duplicates are identified for review and no silent double posting occurs.
4. **Given** an imported investment transaction, **When** the user reviews it, **Then** the user
   explicitly chooses whether that transaction creates a separate cash movement; no cash impact is
   inferred or applied by default.

### User Story 4 - Review Egyptian market observations and analytics (Priority: P2)

As an investor, I want to see sourced EGX prices and fund NAV observations and analyze allocation
and performance, so that I can interpret my portfolio with transparent data limitations.

**Independent Test**: Feed a deterministic, licensed test dataset with explicit timestamps and
corporate-action events; verify displayed observations and analytics against an independently
specified methodology.

**Acceptance Scenarios**:
1. **Given** a configured and contractually approved market-data adapter, **When** observations are
   ingested, **Then** source, instrument identity, effective/as-of time, retrieval time, and
   correction/provenance status are retained.
2. **Given** no authorized provider or no current observation exists, **When** a user views a
   valuation, **Then** the system identifies unavailable or stale information rather than
   fabricating a price.
3. **Given** portfolio history and a chosen benchmark/methodology, **When** performance is shown,
   **Then** the methodology, coverage limitations, cash-flow treatment, and observation dates are
   available to the user.

### User Story 5 - Monitor and communicate portfolio information (Priority: P3)

As an investor, I want watchlists, alerts, reports, and responsive localized access, so I can
monitor relevant information and review it on the devices and language settings I use.

**Independent Test**: Verify watchlist and alert lifecycle, export authorization, responsive
accessibility, and Arabic/English rendering once alert semantics and language policies are agreed.

**Acceptance Scenarios**:
1. **Given** a watchlisted instrument and a configured alert rule, **When** an authorized observation
   satisfies the approved trigger policy, **Then** an alert is created once and its delivery state
   is observable.
2. **Given** a user requests a report/export, **When** the request is processed, **Then** only that
   user's authorized portfolio information is included and sensitive data is not exposed to another
   user.

## Edge Cases

- Late, out-of-order, edited, and duplicated provider rows; deterministic ordering is required for
  replay but no settlement model is implied.
- Partial fills, fractional quantities, negative holdings, and negative cash as recorded portfolio
  states; the application does not impose trading or cash-availability restrictions.
- Monetary inputs with more than two EGP decimal places; the system must not silently round excess
  precision. Non-EGP fees are outside version one.
- Split, bonus issue, rights issue, merger, delisting, cash/stock dividend, and fund-unit changes.
- A fund's NAV may be published less frequently than a listed security's price; timestamps and
  stale-data thresholds differ by source and instrument.
- Missing instrument mapping, reused symbols, Arabic/Latin text, localized numerals, decimal and
  thousands separators, daylight-saving/time-zone boundaries, and malformed encodings.
- Re-upload after partial success; same trade with provider-specific changed identifiers; duplicate
  similarity must not automatically destroy a legitimate repeated transaction.
- Provider outage, delayed/corrected history, revoked credentials, contractual expiry, and rights
  that prohibit storage, display, or redistribution.
- Concurrent edits/imports, retries after timeout, account deletion, export generation, and
  restoration from backup.

## Requirements

### Functional Requirements

- **FR-001**: Users MUST be able to create multiple private portfolios.
- **FR-002**: Users MUST be able to record and inspect investment transactions, cash movements, and
  supported corporate actions as independent record types.
- **FR-003**: The system MUST let users explicitly choose whether a manually entered or imported
  investment transaction creates a separate cash movement; buy/sell transactions MUST NOT affect
  cash automatically.
- **FR-004**: Users MUST be able to add assets and holdings directly without requiring a related
  investment transaction or cash movement.
- **FR-005**: Users MUST be able to edit existing transactions, cash movements, assets, and holdings.
  The system MUST retain internal old-value/new-value/timestamp audit history, not shown in the
  normal user-facing interface.
- **FR-006**: Editing a historical transaction, cash movement, or holding MUST trigger recalculation
  of affected derived holdings and/or balances.
- **FR-007**: Cash balances MAY be negative. The system MUST NOT require cash reconciliation with
  investment transactions or reject a record because of cash availability or position quantity.
- **FR-008**: Version one MUST use EGP only and represent monetary values to two decimal places.
  Currency conversion is out of scope for version one.
- **FR-009**: The system MUST maintain a traceable transaction history and calculate derived holdings
  and cash from their respective source records and explicitly selected cash impacts.
- **FR-010**: The system MUST calculate average cost, realized and unrealized P&L, portfolio
  valuation, allocation, and performance only under a documented, versioned methodology.
- **FR-011**: The system MUST distinguish EGX securities, investment funds (including money-market,
  gold, fixed-income, and equity funds), cash, and future extensible asset classes.
- **FR-012**: The system MUST support instrument price and fund NAV observations with source,
  effective/as-of timestamp, retrieval timestamp when applicable, and data-quality state.
- **FR-013**: The system MUST put external market-data providers behind replaceable adapters and
  MUST enforce documented contractual permissions before ingesting, storing, displaying, or
  redistributing data.
- **FR-014**: The system MUST support CSV and XLSX import with provider-specific parsing,
  configurable/automatic mapping, normalization, validation, duplicate review, preview, partial
  acceptance, and import history.
- **FR-015**: The system MUST preserve source-file provenance and row-level accepted/rejected status
  and MUST avoid silent posting on parser ambiguity or invalid data.
- **FR-016**: PDF statement import is future scope; it MUST NOT be assumed to be available in the
  initial release.
- **FR-017**: The system MUST provide portfolio, sector/asset allocation, benchmark comparison, and
  risk analytics only after methodology and necessary input-data coverage are defined.
- **FR-018**: Watchlists, alerts, reports/exports, and responsive web access are in scope for
  planned releases; their detailed behavior remains to be specified.
- **FR-019**: The system MUST not execute trades, hold assets/cash, or claim to be a broker or
  custodian.
- **FR-020**: The system MUST identify stale, missing, corrected, and estimated data and must not
  present fabricated values as observations.
- **FR-021**: The system MUST isolate each user's portfolio data and enforce authorization on every
  read, write, asynchronous job, and export.
- **FR-022**: The system MUST support import and market-data failure visibility, safe retries,
  idempotent processing where possible, and auditable operational outcomes.
- **FR-023**: The system MUST support Arabic and English and right-to-left presentation in the
  product direction; default language, translation scope, and localization rules require decision.
- **FR-024**: The platform MUST provide data export and a user data deletion/retention policy; exact
  formats and retention periods are **NEEDS DECISION**.

### Non-Functional Requirements

- **NFR-001 Security**: Use a supported authentication approach (Supabase Auth, ADR-006), least
  privilege, secure session handling, encryption in transit and at rest, secret management, and
  security-event auditability. Identity provider is selected; assurance level (MFA strength, account
  recovery) remains **NEEDS DECISION**.
- **NFR-002 Privacy**: Minimize personal/financial data, document data flow and retention, restrict
  logs, and support access/deletion processes subject to applicable legal retention duties.
- **NFR-003 Integrity**: Use exact decimal arithmetic to two decimal places for EGP money and atomic
  persistence for each explicit record operation. Recalculate derived state from current editable
  source records and selected cash-impact records; do not require cash/transaction reconciliation.
- **NFR-004 Availability**: User-entered portfolio records must remain available independently of
  third-party market-data provider outages; stale observations must be labeled.
- **NFR-005 Performance**: Initial latency, throughput, user, and dataset targets are
  **NEEDS DECISION**. Establish measurable SLOs before production launch; do not invent a capacity
  promise.
- **NFR-006 Resilience**: Asynchronous imports and ingestion must be retryable, idempotent where
  feasible, bounded, observable, and recoverable without duplicate financial postings.
- **NFR-007 Accessibility/localization**: Design for responsive web, keyboard access, readable
  financial tables, Arabic/English content, RTL/LTR layout, and locale-aware display without
  changing stored canonical numeric values.
- **NFR-008 Maintainability**: Domain rules must be independent of provider-specific formats and
  infrastructure; module ownership and dependency direction must be documented.
- **NFR-009 Observability**: Provide privacy-safe structured logs, metrics for import/provider
  freshness and failures, request/job correlation, alerts, and operational runbooks.

### Key Entities

- **User**: Account subject and owner of isolated data; authentication identifiers are not portfolio
  identifiers.
- **Portfolio**: User-owned container; EGP is the only supported currency in version one.
- **Instrument**: Canonical identity for a security or fund, distinct from a provider ticker/code.
- **Investment transaction**: Editable user/import-sourced buy, sell, dividend, fee, or corporate
  activity record, independent of cash movement; optional explicit cash-impact choice.
- **Cash movement**: Separately editable EGP cash record; may be explicitly associated with a
  transaction impact but is never inferred as mandatory.
- **Holding entry**: Directly user-entered asset/quantity record that need not have a transaction or
  cash movement.
- **Audit entry**: Internal old value, new value, and timestamp for edits; excluded from normal
  user-facing activity views.
- **Position**: Recalculated derived quantity based on direct holding entries and investment
  transactions; does not imply cost basis or valuation methodology.
- **Market observation**: Sourced price or NAV value with currency, instrument, effective time,
  retrieval time, quality, and licensing context.
- **Import batch / imported row**: File provenance, parser/mapping version, normalized candidate,
  validation results, duplicate assessment, acceptance/rejection state.
- **Corporate action**: Issuer/fund event and its impact on quantities, cash, and cost basis.
- **Benchmark / valuation snapshot**: Analytics inputs/results with methodology and coverage
  provenance.

## Core Business Rules and Decisions Required

Do not treat these recommendations as settled accounting policy:

1. **Cost-basis policy — NEEDS DECISION**: FIFO, weighted average, specific identification, or
   another permitted method; scope may differ by asset type, jurisdiction, and reporting purpose.
2. **Realized/unrealized P&L — NEEDS DECISION**: allocation of fees, taxes, dividends, FX, corporate
   actions, and rounding; whether results are nominal or inflation-adjusted.
3. **Record ordering and quantities — NEEDS DECISION**: deterministic ordering for same-date edits
   and quantity precision. No settlement processing, trading restriction, or cash sufficiency rule
   is part of version one.
4. **Cash-impact choice — RESOLVED**: transactions and cash movements are independent. Cash impact
   is opt-in for both manual entries and imports; negative cash is allowed and no reconciliation is
   required.
5. **Currency — RESOLVED FOR V1**: EGP only; monetary precision is two decimal places. FX and
   additional currencies are deferred.
6. **Performance — NEEDS DECISION**: time-weighted versus money-weighted returns, external cash-flow
   classification/timing, annualization, missing observations, and benchmark alignment.
7. **Pricing — NEEDS DECISION**: close/last/indicative price selection, freshness thresholds,
   fund-NAV publication calendar, market holidays, corrections, and valuation timestamp.
8. **Duplicates and audit retention — NEEDS DECISION**: duplicate confidence threshold/user
   override and audit retention duration. Free edits with internal old/new/timestamp history are
   resolved; edits trigger derived-state recalculation.
9. **Corporate actions — NEEDS DECISION**: event source, effective/ex-date handling, cost-basis
   treatment, fractional entitlements, tax/fees, and restatement policy.
10. **Compliance and policy — NEEDS DECISION**: applicable Egyptian financial, privacy, consumer,
   marketing, and data-localization requirements; professional legal review required.
11. **Identity, retention, and access — PARTIALLY RESOLVED**: supported sign-in/session identity
    is provided by Supabase Auth (ADR-006); MFA requirements, account recovery, deletion/retention
    periods, and export obligations remain **NEEDS DECISION**.

## Success Criteria

- **SC-001**: For agreed representative record scenarios, independently computed expected holdings
  and cash outputs match at two-decimal EGP precision without requiring transactions and cash to
  reconcile to each other.
- **SC-002**: Every displayed valuation can be traced to an identified observation or is explicitly
  marked unavailable; no test scenario silently substitutes missing prices.
- **SC-003**: A user can preview a supported sample import, identify all invalid/ambiguous rows, and
  accept valid rows without duplicate posting on safe retry.
- **SC-004**: Automated authorization tests demonstrate zero cross-user portfolio reads/writes and
  exports across the complete tested API/job boundary.
- **SC-005**: Every external observation and imported event in acceptance tests retains source and
  time provenance and can be traced to its accepted record and derived effect.
- **SC-006**: Production SLOs, recovery objectives, and supported scale are measured and approved
  before release; targets are intentionally not fabricated in this baseline.

## Personas and Journeys

- **Primary**: Individual self-directed investor in Egypt; consolidates manually tracked holdings and
  provider statements.
- **Import-focused investor**: Holds assets across brokerages/fund providers, wants statement
  ingestion but may lack machine-accessible APIs.
- **Analytical investor**: Wants historical performance, allocation, and benchmark context and
  values transparent methodology.
- **Operations/support administrator**: Investigates import, provider freshness, account, and
  security issues with tightly controlled access and audit trail.

## Assumptions

- The first release is a web application for individual use, not a broker, custodian, order router,
  tax filing service, or source of investment advice.
- Users can manually enter activity if provider integration is unavailable.
- CSV/XLSX support is intended; no named brokerage, API, document format, data license, or provider
  capability is confirmed.
- Egyptian market instruments and funds require a maintained canonical instrument identity and
  sourced observations, not hard-coded provider symbol assumptions.
- English and Arabic, EGP, and Egypt are primary localization context; exact product defaults remain
  open.
- Version one is EGP-only with monetary values represented to two decimal places; cash impact is
  explicitly selected and negative cash is permitted.
- The platform begins as a single deployable application; future independent scaling is possible
  without introducing service boundaries prematurely.
- Stack choices recorded in ADR-004/ADR-005/ADR-006 (web, API, managed infrastructure) are accepted;
  remaining `plan.md` stack choices are recommendations pending owner review, not user-mandated
  requirements.

## Out of Scope

- Trade execution, custody, fund subscription/redemption, payments, and brokerage account login
  credential collection.
- Promising APIs, free data, redistribution rights, real-time prices, complete instrument coverage,
  or provider uptime.
- Personalized investment advice, forecasts, automated trading, and AI insights.
- PDF statement parsing in the initial milestone.
- A production-grade risk engine before approved methodology and data coverage.
