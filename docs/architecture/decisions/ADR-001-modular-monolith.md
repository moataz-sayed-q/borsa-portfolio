# ADR-001: Start with a Modular Monolith

- **Status**: Proposed
- **Date**: 2026-12-12

## Context

Portfolio ledger, import acceptance, instrument identity, and analytics share sensitive data and need
transactional guarantees. No independent team boundaries, scale profile, availability target, or
deployment budget were supplied.

## Decision

Start with a modular monolith and one PostgreSQL database. Keep business modules with explicit
ownership and contracts. Deploy API and worker as separate process roles from the same codebase when
needed. Do not add inter-module network calls or service databases.

## Alternatives

- **Microservices**: defer. They add distributed transactions, service authorization, deployment,
  tracing, and eventual consistency without a demonstrated independent scaling/ownership need.
- **Single undifferentiated application**: reject. It obscures financial, import, and provider
  boundaries and encourages cross-domain mutation.
- **Serverless functions**: defer until job and latency characteristics are known; long-running
  imports and ledger transactions need clear execution/consistency boundaries.

## Consequences

- Simpler local development and atomic ledger/import acceptance.
- Requires module dependency enforcement and tests to avoid a monolith becoming tightly coupled.
- A module can later be extracted behind its existing contract after measured need; extraction will
  require explicit consistency and migration design.

## Revisit when

Independent ownership, materially different scaling, isolation/compliance boundary, or availability
need is measured and the operational cost is funded.
