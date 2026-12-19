# ADR 0002: Offline-First Client Data

- Status: Accepted as product and architecture requirement
- Date: 2026-12-19

## Context
Target users may have intermittent connectivity. Core workflows must remain available without a live network connection.

## Decision
Clients maintain local persistent data and a durable outbox. Local writes and outbox entries are committed atomically. Synchronization is retryable and idempotent. Events and measurements are append-oriented; mutable records use versioning and explicit conflict policies. The server validates authorization and schema before accepting changes.

## Consequences
Benefits: useful operation during outages and recoverable queued work. Trade-offs: conflict handling and migrations are more complex; local data needs device security; sync state must be clear.

## Required validation
Test app restarts, offline writes, retries, duplicate delivery, partial failure, clock drift, concurrent edits and schema upgrades with pending changes. Do not claim production sync until these tests pass.