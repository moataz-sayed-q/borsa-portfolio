# Financial Calculation Readiness Checklist

This is a decision/review gate, not a chosen accounting policy. Do not check a policy item until
approved by accountable product/finance/legal owners and backed by deterministic test vectors.

## Transactions and positions

- [ ] Deterministic replay ordering for same-date records and record edits is defined.
- [x] Negative cash is allowed; no cash-availability restriction or cash reconciliation is imposed.
- [x] Transactions, cash movements, and direct holdings are independent; transaction cash impact is
  explicit and optional.
- [ ] Direct holding entries and transaction quantity changes have a deterministic replay rule.
- [ ] Quantity precision and rounding are defined per asset/instrument.
- [ ] Duplicate identity and manual override behavior are defined.
- [ ] Corporate-action types, effective dates, fractional entitlements, and restatement are defined.

## Cost and returns

- [ ] Cost-basis method and scope (instrument, portfolio, account, asset class) are approved.
- [ ] Buy/sell commissions, taxes, levies, and other charges treatment is approved.
- [ ] Dividend/distribution, withholding, reinvestment, and ex/pay-date treatment is approved.
- [ ] Realized/unrealized P&L definitions, display currency, and sign conventions are approved.
- [ ] Time-weighted/money-weighted return methodology, external flow timing, and annualization are
  approved.
- [ ] Benchmark selection, alignment, missing-period, and comparison rules are approved.

## Currency, valuation, and precision

- [x] Version one currency is EGP only; monetary precision is two decimal places and FX is out of
  scope.
- [ ] Future multi-currency support requires an approved FX source, direction, timestamp,
  stale/missing behavior, and rounding policy.
- [ ] Price/NAV source precedence, effective timestamp, market calendar, and freshness policy are
  defined per asset class.
- [x] Monetary precision is two decimal places; excess precision is not silently rounded.
- [ ] Quantity precision and overflow behavior are defined.
- [ ] Historical data corrections and valuation restatement behavior are defined.

## Verification and audit

- [ ] Independently reviewed examples cover normal, boundary, edit, and direct-entry cases.
- [ ] Property/invariant tests verify holdings/balance recalculation, audit capture, and idempotency;
  they do not require investment transactions and cash movements to reconcile.
- [ ] Every displayed result identifies methodology version and data coverage/as-of provenance.
- [ ] Difference tolerances and escalation/reconciliation procedures are defined.
- [ ] Changes to calculation policy include migration/restatement and user communication plans.
