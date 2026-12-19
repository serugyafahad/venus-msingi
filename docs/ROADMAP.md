# Roadmap and First Milestone

## Strategy
Build Msingi Core first, then Msingi Energy. Do not attempt all industries simultaneously. Validate customer problems before costly integrations or predictive features.

## 24-month indicative roadmap
| Phase | Timing | Scope | Exit evidence |
|---|---|---|---|
| P1 Foundation | Months 1–3 | Identity, organisations, assets, relationships, events, measurements, local persistence, sync foundation, API and basic web UI | Core acceptance demo |
| P2 Physical integration | Months 4–6 | Imports, manual field capture, device adapters, sensor/gateway integration and energy asset types | Real measurement ingestion with provenance and recovery |
| P3 Intelligence | Months 7–10 | Energy analytics, anomaly detection, forecasting experiments and alerts | Independent validation and uncertainty reporting |
| P4 Simulation | Months 11–14 | Solar, battery, load and scenario models | Reference cases and model validation report |
| P5 Pilots | Months 15–18 | Target facility pilots, baseline, deployment and outcome measurement | Customer evidence, reliability and willingness-to-pay findings |
| P6 Expansion | Months 19–24 | Multi-organisation hardening, integrations, SDK/API and regional readiness | Production gates and repeatable deployment |

Dates are estimates. Phase completion depends on evidence, not calendar expiry.

## Release gates
- G1 Core integrity: records persist, validate and respect organisation boundaries.
- G2 Offline integrity: local operation, retries, idempotency and conflicts pass tests.
- G3 Physical data: units, timestamps, source and quality are preserved.
- G4 Analytical validity: calculations match independent references; gaps and uncertainty are visible.
- G5 Simulation validity: assumptions, model version and limitations documented; benchmark tests pass.
- G6 Customer value: pilot baseline and outcomes show measurable benefit and credible willingness to pay.
- G7 Production readiness: security, monitoring, backups, incident response and deployment procedures pass review.

## M1 — Msingi Core Foundation
Duration: first three-week engineering increment within the three-month foundation phase.

### Week 1 — Repository and infrastructure
- Confirm development environment and pinned versions.
- Configure Python backend and TypeScript workspace.
- Establish FastAPI entry point and health check.
- Configure SQLite and PostgreSQL development path.
- Add migrations, CI and environment templates.
- Document clean setup.

Acceptance: a clean environment installs dependencies, runs migrations, starts the API and passes initial CI.

### Week 2 — Domain foundation
- Organisation and asset models/services.
- Typed asset relationships.
- Event ledger and measurement schema.
- Validation and tenant-scope tests.
- Versioned API routes and OpenAPI.

Acceptance: valid records can be created/read; invalid and cross-organisation access is rejected; measurements preserve units, source and timestamps.

### Week 3 — Interface and integrated demonstration
- Basic React workspace.
- Organisation overview.
- Asset registration and list.
- Relationship view.
- Event and measurement history.
- API integration, error states and integration tests.

Acceptance: user completes the scenario below without direct database editing; all required tests pass.

## M1 demonstration
1. Start the local application.
2. Create an organisation named Example Clinic.
3. Register a solar installation.
4. Register a battery and link it to the solar system.
5. Register refrigeration equipment and record its battery dependency.
6. Record a battery voltage observation with unit, source and timestamp.
7. Record an equipment inspection event.
8. View assets, relationships and history.
9. Restart and confirm persistence.
10. Run the automated test suite.

## Provisional quality targets
All required CI checks pass; tenant-isolation tests pass; duplicate event delivery is idempotent; records survive restart; basic local API p95 target below 300 ms on documented hardware and dataset. These are targets, not measured claims.

## M1 exclusions
No production-grade multi-device sync claim, live sensor network, predictive maintenance claim, autonomous electrical control, full Android/desktop release or multi-industry suite.

## Review cadence
Review weekly: compare work to acceptance criteria, list blockers/risks, update issues, record decisions and demonstrate working behaviour. Do not advance a phase just because its end date arrives.