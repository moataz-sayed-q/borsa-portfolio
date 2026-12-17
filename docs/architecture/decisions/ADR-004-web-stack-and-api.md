# ADR-004: React/TypeScript Web Client

- **Status**: Accepted for the web client; backend recommendation superseded by [ADR-005](ADR-005-python-backend-stack.md)
- **Date**: 2026-12-12

## Context

The product is a responsive authenticated web application with portfolio views, file import preview,
and API-driven integrations. Public SEO is not a stated product need.

## Decision

Use React + Vite and TypeScript for the web client. The backend is Python + FastAPI + SQLAlchemy as
decided in ADR-005. OpenAPI is the boundary contract; generate or validate TypeScript client types
from the API schema. Keep web and API independently buildable and financial policy framework-agnostic.

## Alternatives

- Next.js: reconsider if public SEO or server rendering becomes a confirmed requirement.
- Other frontend frameworks: reconsider only if team constraints or product requirements materially change.

## Consequences

- React/Vite supports a separately deployable responsive client.
- TypeScript and Python are separate runtimes; OpenAPI generation/validation is required to prevent
  client/server contract drift.
- This decision does not prescribe application components or install dependencies.

## Revisit when

Confirmed SEO/server-rendering needs or a material change in team/frontend constraints.
