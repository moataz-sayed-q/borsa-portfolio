# Requirements Quality Checklist: Borsa Portfolio Product Foundation

**Purpose**: Review product requirements for testability, completeness, clarity, and safe financial
semantics.
**Created**: 2026-12-12
**Feature**: [spec.md](../spec.md)
**Review Ownership**: Reviewer-owned. A checked item means its requirement quality was assessed, not
that product implementation exists.

## Scope and personas

- [x] CHK001 Target user and product purpose are explicit.
- [x] CHK002 Product is distinguished from broker, custodian, advice, or order execution.
- [x] CHK003 Core user journeys have priority and independent verification approach.
- [x] CHK004 Out-of-scope PDF parsing and AI are not silently included.
- [ ] CHK005 Product owner approves the first release boundary and MVP priorities.

## Financial/domain requirements

- [x] CHK006 Version one EGP currency and two-decimal monetary precision are explicit; binary
  floating point and silent excess-precision rounding are prohibited.
- [x] CHK007 Investment transactions, cash movements, direct holdings, and derived summaries are
  distinct.
- [x] CHK008 Transaction cash impact is optional and explicitly chosen for manual entry and imports.
- [x] CHK009 Direct assets/holdings do not require a transaction or cash movement; negative cash is
  allowed and no cash reconciliation is required.
- [x] CHK010 Free edits create internal before/after/timestamp audit entries and recalculate derived
  state without showing audit details in normal views.
- [x] CHK011 Missing, stale, corrected, and sourced observations have explicit states.
- [x] CHK012 Unresolved accounting policies are named rather than silently assumed.
- [ ] CHK013 Cost-basis, realized P&L, fees/tax, performance, and corporate-action
  policies are approved by accountable owners.
- [ ] CHK014 Independent calculation examples and projection verification criteria are approved;
  mandatory cash reconciliation is not required.

## Import and integration requirements

- [x] CHK015 Import preview, row validation, duplicate assessment, partial acceptance, and history
  are specified at capability level.
- [x] CHK016 Import provenance and untrusted-file risks are addressed.
- [x] CHK017 Provider access and redistribution rights are not assumed.
- [ ] CHK018 First real brokerage/fund provider and authorized sample statements are selected.
- [ ] CHK019 Provider licensing, coverage, correction, freshness, retention, and rate-limit terms
  pass legal/procurement review.

## Security, privacy, and operations

- [x] CHK020 Tenant isolation includes API, asynchronous jobs, and exports.
- [x] CHK021 Authentication/provider choices are recommendations, not fabricated decisions.
- [x] CHK022 Privacy, retention, and local legal obligations are explicit review gates.
- [ ] CHK023 Identity, MFA, session, account recovery, data deletion, and support-access policy are
  approved.
- [ ] CHK024 Egyptian legal/privacy/product classification review is complete.
- [ ] CHK025 Scale, SLO, RPO/RTO, and production operating budget are measurable and approved.

## Localization and success

- [x] CHK026 Arabic/English, RTL, and locale-aware financial presentation are identified.
- [ ] CHK027 Default language, numeral policy, calendar/time zone, and currency display are validated
  with target users.
- [x] CHK028 Success criteria are measurable without inventing market coverage or throughput claims.
- [ ] CHK029 User acceptance criteria and initial production thresholds are approved.

## Notes

Open review items are intentional owner/legal/finance gates; do not check them based solely on
architecture recommendation.
