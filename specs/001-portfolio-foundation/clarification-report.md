# Clarification Report

**Feature**: [Product Foundation](spec.md)
**Date**: 2026-12-12
**Method**: Spec Kit clarification taxonomy applied to product scope, domain/data, user experience,
quality attributes, integrations, edge cases, and acceptance criteria.

## Coverage Summary

| Area | Status | Outcome |
|---|---|---|
| Product purpose / target user | Clear | Egyptian individual investors; consolidated informational portfolio tool |
| Main user journeys | Clear | Record/review portfolio, record activity, import, analyze/monitor |
| Initial scope / exclusions | Partial | CSV/XLSX intended; PDF later; no trade execution. Release boundary needs owner sign-off |
| Instrument and event domain | Partial | Concepts identified; accounting and lifecycle rules remain undecided |
| Financial calculations | Partial | EGP-only/two-decimal cash and independent cash-impact choices are resolved; cost basis, fees/tax, performance, and rounding outside the EGP scale remain open |
| Provider integrations / rights | Partial | Adapter boundary required; no provider, API, dataset, or rights confirmed |
| Security / privacy | Partial | Tenant isolation and secure design required; identity, legal basis, retention, MFA unresolved |
| Quality / capacity targets | Missing | No scale, SLO, RPO/RTO, or latency target supplied |
| Localization | Partial | Egypt, EGP, Arabic/English direction identified; defaults and policy unresolved |
| Import handling | Clear at capability level | Preview, validation, duplicate handling, partial acceptance and history required |

## Important Clarifications Encoded

- A market observation is distinct from a user trade or fund transaction; price/NAV has explicit
  source and time provenance.
- Holdings derive from direct holding entries and investment transactions; cash derives separately
  from direct cash movements and only explicitly selected transaction impacts. Editable source
  records are audited internally.
- Missing/stale data cannot silently appear current; provider outages cannot block access to
  user-entered records.
- Provider integrations and file parsers are replaceable adapters. Commercial, API, access, and
  redistribution rights must be verified before use.
- Financial calculation policies are intentionally recorded as **NEEDS DECISION** in `spec.md`;
  recommendations in architecture notes are not silently promoted to requirements.
- Version one uses EGP only with two-decimal monetary precision. Investment transactions, cash
  movements, and direct holding entries are independent; transaction cash impact is an explicit
  optional choice for manual entry and import. Negative cash is allowed, and cash reconciliation is
  not required.
- Users may edit records; internal audit entries retain old value, new value, and timestamp without
  exposing that history in normal portfolio views. Historical edits recalculate derived holdings
  and balances.
- No trading restrictions, settlement model, or mandatory cash/position sufficiency checks are
  introduced.
- “Smart” import is constrained to mapping and normalization assistance; no AI capability is
  assumed for the initial release.

## Outstanding Owner Decisions

See `spec.md` § Core Business Rules and Decisions Required and
`../../docs/architecture/risk-register.md`.
The remaining product decisions are deterministic record ordering/quantity precision, cost basis,
fees/tax, performance/pricing, audit retention, legal/privacy review, identity/access, and provider
data licensing. EGP-only cash and transaction semantics described above are resolved.

## Clarification Exit

The specification has sufficient shape for architecture planning, but it is **not** a final
accounting, legal, security, or release acceptance policy. Planning may proceed with explicit
assumptions and decision gates; implementation of affected behavior must wait for owners to resolve
the relevant items.
