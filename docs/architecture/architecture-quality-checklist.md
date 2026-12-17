# Architecture Quality Checklist

**Purpose**: Gate architecture changes and first production deployment.

## Boundaries and complexity

- [x] ARCH001 Initial design uses a modular monolith; no speculative microservices or cache.
- [x] ARCH002 Domain ownership and adapter boundaries are documented.
- [x] ARCH003 Proposed repository structure has clear responsibilities and no empty-directory requirement.
- [ ] ARCH004 Each new package, service, datastore, or dependency has an evidence-backed need and exit path.
- [ ] ARCH005 Module dependency direction is checked automatically or in CI.

## Financial integrity and privacy

- [x] ARCH006 Exact-decimal requirement and unresolved policy gates are documented.
- [x] ARCH007 Editable transaction, cash, and direct-holding source records are separated from
  audited changes and recalculated projections.
- [x] ARCH008 Tenant isolation includes jobs, storage, logs, and exports.
- [ ] ARCH009 A threat model and legal/privacy assessment have been approved.
- [ ] ARCH010 Financial test vectors, replay, edit audit, and derived-state recalculation pass
  independent review without requiring cash reconciliation.

## Integration and operation

- [x] ARCH011 Market-data integration does not assume provider or redistribution rights.
- [x] ARCH012 Durable jobs, retry/idempotency, source freshness, and failure visibility are addressed.
- [ ] ARCH013 Provider contract, sample files, and legal/technical acceptance tests are approved.
- [ ] ARCH014 SLO, RPO/RTO, backup restore, monitoring, and runbooks are validated.
- [ ] ARCH015 Capacity tests justify any cache, specialized store, service split, or scale claim.

## User-facing quality

- [x] ARCH016 Responsive web, Arabic/English direction, and RTL are included as product requirements.
- [ ] ARCH017 Accessibility and localization acceptance is tested with target users.
- [ ] ARCH018 Stale/missing prices, unsupported instruments, and calculation limitations are clear in UI.
