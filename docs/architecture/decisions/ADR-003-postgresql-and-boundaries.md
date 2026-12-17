# ADR-003: PostgreSQL System of Record and Replaceable Adapters

- **Status**: Proposed
- **Date**: 2026-12-12

## Context

The application combines user ownership, financial events, staged imports, and sourced market
observations. External provider availability and rights are unknown.

## Decision

Use PostgreSQL as the initial system of record. Model ownership, activity, imports, instruments, and
observations relationally with constraints and transactional writes. Put brokerage file formats and
market-data sources behind replaceable adapter interfaces. Preserve canonical identities and source
provenance. Do not select or imply an external source.

## Alternatives

- Document database: reject for initial financial authority because relational integrity and atomic
  multi-record acceptance are central.
- Separate time-series database: defer pending measured volume/query needs.
- Provider-specific schema throughout application: reject due to lock-in and unstable identifiers.
- Cache/Redis from day one: defer; no measured read-throughput need justifies operational cost.

## Consequences

- Strong transactional and relational integrity with broadly understood operations.
- High-volume market observations may eventually need partitioning or a specialized store; preserve
  interfaces and benchmark before migration.
- PostgreSQL-backed work may compete with product queries; monitor and move queue only with evidence.
- Contract, rights, and source metadata become part of data architecture, not a procurement afterthought.
