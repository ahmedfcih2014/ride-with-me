# ADR-0002: MongoDB for Documents, MySQL for Money

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-30 (`29ad247`, `69ecd23`) |
| Related | [Data Model](../../DATA_MODEL.md), [§1.2](../01-context-and-containers.md#12-containers-c4-level-2), [§5](../05-cross-store-consistency.md), NFR-8 |

## Context
Most data is document-shaped and changes often: users, profiles, rides with JSON snapshots, offers, audit records, lookups. Financial data (invoices, payment transactions) needs strict ACID transactions, relational links (one transaction covers many invoices) and reports by date, status and method (FR-ADM-5).

## Decision
- **MongoDB** (replica set) for documents: identity, profiles, rides, offers, ride audit, outbox, promotions, lookups.
- **MySQL** (InnoDB) for money: invoices, payment transactions, their link table, payment audit, the event inbox.
- Each store is owned by specific modules; cross-store references are IDs stored as strings (DR-2).

## Alternatives Considered
| Option | Why not |
|---|---|
| MongoDB only | Multi-document transactions exist but money benefits from relational constraints (unique keys, foreign keys, `SELECT ... FOR UPDATE`) and SQL reporting. |
| MySQL only (or PostgreSQL with JSON) | Workable, but the project deliberately explores document modelling for ride data and snapshots; the split keeps the financial schema small and strict. |

## Consequences
- **Good:** each kind of data lives in the store that fits it; financial writes are fully ACID (FR-INV-9).
- **Bad:** no transaction spans both stores. Every action that writes to both needs an explicit pattern (outbox, idempotent consumer, reconciliation): see [ADR-0012](0012-outbox-and-redis-streams.md) and [ADR-0013](0013-forward-only-saga-and-reconciliation.md). Two databases to run, back up and monitor.
- MongoDB must run as a **replica set** for multi-document transactions (accept, outbox).
