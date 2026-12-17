# Conceptual Data and Financial Model

This is a domain design, not an application schema, ORM model, or migration.

## Boundary Contexts

| Context | Owns | Must not own |
|---|---|---|
| Identity and access | User principal mapping, sessions/claims, authorization policy | Investment history |
| Portfolio ledger | Portfolios, editable investment transactions, independent cash movements, direct holding entries, audit history, derived projections | Provider raw data or market-price authority |
| Instrument reference | Canonical assets, identifiers, classifications, provider identifier mapping | User holdings |
| Market data | Sourced price/NAV observations, freshness and rights metadata | User transaction truth |
| Import | Upload batch, source-row provenance, mapping/parser version, staged candidates and outcomes | Unreviewed rows as posted financial transactions |
| Analytics | Reproducible calculations and snapshots with methodology/version and input coverage | Authoritative ledger events |
| Notifications/reporting | User preferences, generated artifact access, delivery status | Cross-tenant access decisions |

## Conceptual Relationships

- A user owns portfolios, watchlists, import batches, alerts, and reports.
- Version one portfolios use EGP only. Monetary values have two decimal places; FX and other
  currencies are out of scope.
- Investment transactions, cash movements, and direct holding entries are independent editable
  records. A user may explicitly opt a manual/imported transaction into a separate cash impact.
- A direct holding entry can establish an asset and quantity without any investment transaction or
  cash movement.
- A position is recalculated from direct holding entries and investment transactions. A cash balance
  is recalculated from cash movements and only those optional transaction cash impacts the user
  selected. Cash may be negative; no mandatory cash reconciliation exists.
- A historical edit triggers recalculation of affected holdings and/or cash balances.
- Editing an investment transaction with an optional cash impact requires the cash-impact choice to
  remain explicit; changing that choice updates the separate cash movement and recalculates cash.
- An audit entry stores old value, new value, and timestamp for record edits. It is internal and not
  shown in normal user-facing portfolio views.
- A provider instrument identifier maps to, but is not the identity of, a canonical instrument.
- A market observation belongs to an instrument and data source and includes value, currency,
  effective/as-of time, retrieval time, quality and rights metadata.
- An import batch has source-file checksum, uploader, parser/mapping version, staged rows, user
  decision, and commit outcome. Each staged row retains source row number and validation details.
- Users can edit existing records freely. The current record reflects the edit and an internal audit
  entry records before/after values and timestamp. Audit retention and deletion interaction remain
  to be decided.

## Financial Representation and Invariants

- Represent EGP money using exact decimal arithmetic to two decimal places; persist the currency
  explicitly. Do not round silently at input boundaries.
- Define instrument quantity precision independently from currency precision.
- Version one monetary records are EGP; no FX conversion or multi-currency aggregation is performed.
- Transaction record dates and edit timestamps support deterministic replay. No settlement model is
  implied.
- Each explicit record operation persists independently. An optional cash-impact choice creates a
  separate cash movement; investment transactions do not automatically change cash.
- Any derived holdings/balance projection is reproducible from current source records. Editing a
  historical record recalculates affected projections.
- Rejected/unreviewed staged import rows cannot change holdings or cash.
- An imported transaction must carry an explicit cash-impact choice before any cash movement is
  created.
- Negative cash and negative net holdings are representable; the application does not impose
  trading/settlement restrictions or require cash-to-transaction reconciliation.
- Each record and asynchronous command is tenant-authorized; uniqueness and idempotency keys are
  scoped to the correct user/source/batch semantics.

## Event Categories (Conceptual)

Investment transactions (buy, sell, dividend/distribution, fee/commission/tax), independent cash
movements (deposit/withdrawal), direct holding entries, corporate actions, and valuation observations.
Cash-impact association is explicit and optional. Version one uses EGP only with two-decimal monetary
precision.

## Decisions Blocking Calculation Implementation

Cost-basis method; realized gain allocation; treatment of fees/taxes/dividends and distributions;
quantity precision; performance cash-flow classification; stale-price policy; duplicate policy; and
audit retention. Free edits with internal before/after/timestamp history, EGP-only two-decimal money,
optional cash impact, and recalculation after historical edits are resolved. See `spec.md`.
