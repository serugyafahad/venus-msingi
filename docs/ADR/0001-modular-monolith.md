# ADR 0001: Start with a Modular Monolith

- Status: Accepted as initial direction
- Date: 2026-12-19

## Context
The platform needs clear boundaries between identity, organisations, assets, relationships, events, measurements, synchronization, workflows and engines. The initial team and product are small. Distributed services would add deployment and operational complexity before scale or independent boundaries are proven.

## Decision
Start with one backend deployment organized as a modular monolith. Each domain owns its rules and interfaces. Applications use documented API contracts. Extract services only when evidence demonstrates a concrete need.

## Consequences
Benefits: simpler local development, fewer operational dependencies and easier early transactions. Trade-offs: discipline is needed to prevent coupling; later extraction may require data/interface migration.

## Revisit when
Independent scaling, security isolation, team ownership, release cadence or reliability requirements justify extraction. Record evidence and migration plan in a superseding ADR.