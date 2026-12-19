# System Architecture

## Architecture decision
Start with a modular monolith: one backend deployment with strict, independently testable domain modules. Avoid microservices until evidence demonstrates a scaling, security, team or deployment need.

## Logical layers
1. Clients: Web, Windows Desktop and Android.
2. API/application layer: authentication, validation, authorization and use cases.
3. Domain and engines: identity, organisations, assets, Reality Graph, events, measurements, sync, workflows, analytics and simulation.
4. Infrastructure: local/central databases, object storage, messaging and deployment.

## Proposed technology baseline
| Area | Proposed technology | Notes |
|---|---|---|
| Backend | Python + FastAPI | Typed API and scientific ecosystem |
| Web | React + TypeScript | Shared interface |
| Desktop | Tauri + React | Validate Windows packaging and native integration |
| Android | Capacitor + React initially | Validate background sync and device lifecycle; native Kotlin modules if needed |
| Local DB | SQLite | Offline persistence |
| Server DB | PostgreSQL | Central transactional store |
| Geospatial | PostGIS | Add when spatial queries are needed |
| Device messaging | MQTT adapter | Not required for first milestone |
| Numerical computing | NumPy, SciPy, Pandas | Validated domain calculations |
| Visualization | Three.js/WebGL where justified | Use 3D only when it helps the task |
| Tests | Pytest, Vitest, Playwright | Backend, UI and end-to-end |
| Deployment | Docker | Reproducible services |

These are proposed choices. Pin versions after feasibility tests and record changes in ADRs.

## Core module boundaries
- Identity: users, credentials, sessions and roles.
- Organisations: tenants, workspaces and membership.
- Assets: typed physical/digital asset records.
- Reality Graph: typed relationships and dependency traversal.
- Events: attributable operational history.
- Measurements: observations, units, timestamps and quality.
- Evidence: controlled metadata and attachment references.
- Synchronization: device identity, durable outbox/inbox, acknowledgements and conflict handling.
- Workflows: work orders and state transitions.
- Integrations: external APIs, file imports and device adapters.
- Analytics and simulation: derived metrics and versioned models.
- Prediction/AI: optional advisory services, never required for core persistence.

## Data model
Initial entities: Organisation, Workspace, User, Role, Membership, Asset, AssetType, Relationship, Event, Measurement, Evidence, Device, DataSource, Location, WorkOrder, Simulation, SimulationRun, Prediction and AuditRecord. Use stable UUID/ULID identifiers. Tenant-owned records carry organisation scope. Store timestamps in UTC and preserve device-reported time separately from server receipt time.

Relationships are typed: physical connection, power dependency, ownership, location, operational dependency or data-source relationship.

## Offline-first flow
1. Client validates input locally.
2. One local transaction writes the record and outbox entry.
3. UI reads local data immediately.
4. When online, sync sends queued changes with stable idempotency keys.
5. Server validates schema and authorization.
6. Server commits and acknowledges.
7. Client marks the item synchronized and retrieves permitted changes.

Sync must tolerate retries, app restarts, partial uploads and duplicate delivery. Measurements and events are append-oriented. Mutable assets use versioning and explicit conflict resolution. Never apply last-write-wins to all data types. Track client and server times because device clocks can be wrong.

## API conventions
Base path: /api/v1/. Initial resources: /auth, /organisations, /workspaces, /assets, /relationships, /events, /measurements, /devices, /sync, /work-orders, /simulations and /analytics. Use OpenAPI, typed schemas, pagination, consistent errors, request IDs and server-side authorization.

## Security
Use modern password hashing, secure session lifecycle, TLS, least privilege, tenant isolation, secret management, encrypted backups, audit logs, dependency scanning and a documented threat model. Do not store credentials in source control.

## Deployment
Development uses local services and SQLite/PostgreSQL. Pilot uses hosted API/PostgreSQL with local clients and optional device gateway. Production requires monitoring, tested backups, staged migrations, TLS and recovery procedures. Kubernetes is not required for the initial product.

## Evolution triggers
Extract a service only when independent scaling, security isolation, release cadence, team ownership or measurable operational bottlenecks justify it. Record evidence and migration plan in an ADR.