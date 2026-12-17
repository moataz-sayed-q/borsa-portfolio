# ADR-002: Treat User Records as Source Data and Rebuild Derived State

- **Status**: Accepted for the tracking model; calculation policies remain unresolved
- **Date**: 2026-12-13

## Context

Users need editable investment records, independent cash movements, direct holdings, and derived
portfolio summaries. A trading ledger, mandatory cash reconciliation, or settlement model is not
required. Product rules now specify EGP-only two-decimal money, optional transaction cash impact,
negative cash, direct holdings, free edits, internal before/after audit history, and recalculation
after historical edits.

## Decision

Current user-entered investment transactions, cash movements, and direct holding entries are
independent source records and may be edited. Each edit records old value, new value, and timestamp
in an internal audit history that is not shown in normal user-facing views. Direct holdings need not
have related transactions or cash movements.

Derived holdings are recalculated from direct holding entries and investment transactions. Cash
balances are recalculated from independent cash movements and only explicitly selected optional
transaction cash impacts. A buy or sell never changes cash automatically. Negative cash is valid;
cash-to-transaction reconciliation, trading restrictions, and settlement rules are not imposed.
Historical edits trigger recalculation of affected derived state. Monetary values use exact decimal
EGP to two decimal places in version one.

This does **not** commit to FIFO, average cost, a particular return measure, or event sourcing as a
system-wide architecture. Settlement processing is out of scope for version one.

## Alternatives

- Mutable derived summaries without an audit log: rejected because they cannot reliably explain or
  recalculate state. Editable source records with before/after audit history are accepted.
- Full event-sourced framework: rejected as unnecessary; editable source records, internal audit
  history, and rebuildable projections are sufficient initial design.
- Floating point: rejected for exact money/unit calculations.

## Consequences

- Strong audit and replay capabilities; projections need recalculation/rebuild tooling after edits.
- Cash movements and investment records remain separate; optional linkage must not imply a required
  cash effect or reconciliation.
- Storage and query complexity exceeds mutable balance fields; justified by financial traceability.

## Revisit when

Revisit only if product adds multi-currency, trading/settlement, or accounting features. Cost basis,
fees/tax, corporate actions, and performance remain separate policies for the outputs that need them.
