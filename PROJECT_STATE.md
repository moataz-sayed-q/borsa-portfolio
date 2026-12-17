# Project State

## Product
Borsa Portfolio

## Current Phase
Foundation Complete

## Accepted Stack
- React
- TypeScript
- Vite
- Python
- FastAPI
- SQLAlchemy
- Alembic
- PostgreSQL (Supabase-managed)
- Supabase Auth
- Supabase Storage
- OpenAPI contracts

## Architecture
Modular Monolith

## Completed
- Product Specification
- Architecture
- ADRs
- Risk Assessment
- Initial Development Roadmap

## Current Milestone
Financial Rules Approval; first transaction-to-summary vertical slice documented, not implemented

## Confirmed Product Rules
- EGP only in version one; monetary values use two decimal places
- Cash may be negative; no mandatory cash reconciliation
- Investment transactions, cash movements, and direct holdings are independent
- Cash impact is an explicit choice for manual and imported transactions
- Direct holdings do not require transactions or cash movements
- Records are editable; internal old/new/timestamp audit is not shown in normal views
- Historical edits recalculate affected derived holdings and balances
- No trading restrictions or settlement rules

## Pending
- Deterministic Record Ordering
- Quantity Precision
- Cost Basis Policy
- Fees and Taxes
- Performance Methodology
- Audit Retention Duration

## Next Step
Resolve remaining quantity/order semantics; then obtain approval before Git initialization or
implementation.
