# Product Specification

## Scope
Msingi Core is the shared foundation. Msingi Energy is the first domain application. Initial clients are Web, Windows Desktop and Android.

## User roles
- Organisation owner: manages organisation and members.
- Administrator: manages assets, devices and access.
- Engineer/operator: reviews measurements and records events.
- Technician: handles assigned maintenance work.
- Analyst: accesses approved data and reports.
- Viewer/auditor: read-only access.

Permissions must be enforced by the backend, not merely hidden in the interface.

## Core functional requirements
| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| CORE-001 | Organisation management | P0 | Create, read, update and deactivate with audit history |
| CORE-002 | Identity and access | P0 | Authenticated users access only permitted records |
| CORE-003 | Asset registry | P0 | Stable IDs, typed assets and validated fields |
| CORE-004 | Asset relationships | P0 | Typed links; reject invalid and cross-tenant links |
| CORE-005 | Event ledger | P0 | Timestamped attributable events persist |
| CORE-006 | Measurements | P0 | Value, unit, source, quality and timestamps persist |
| CORE-007 | Local persistence | P0 | Core records remain usable offline |
| CORE-008 | Synchronization | P0 | Retry safely, deduplicate and expose conflicts |
| CORE-009 | Auditability | P0 | Sensitive changes are attributable |
| CORE-010 | Evidence attachments | P1 | Controlled attachment metadata and storage |
| CORE-011 | Geospatial data | P1 | Validated geographic coordinates |
| CORE-012 | Workflows | P1 | Work orders with controlled state transitions |
| CORE-013 | Integration API | P1 | Versioned documented interface |
| CORE-014 | Analytics | P1 | Query metrics over a defined period |
| CORE-015 | Simulation framework | P2 | Versioned model, inputs, outputs and assumptions |
| CORE-016 | AI provider abstraction | P2 | Replaceable provider; Core works without AI |

## Msingi Energy requirements
| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| EN-001 | Register energy assets | P0 | Model meters, supplies, generators, PV, inverters, batteries and loads |
| EN-002 | Import measurements | P0 | Validate schema, time, unit and source |
| EN-003 | Manual measurements | P0 | Authorized sourced observation can be entered |
| EN-004 | Power and energy calculations | P0 | Match independently checked reference cases |
| EN-005 | Consumption history | P1 | Time series show gaps and data quality |
| EN-006 | Fault and maintenance records | P1 | Events and work orders link to assets |
| EN-007 | Solar and battery monitoring | P1 | Supported metrics displayed with correct units |
| EN-008 | Alerts | P1 | Configurable, explainable and auditable |
| EN-009 | Performance estimates | P2 | Method, assumptions and uncertainty displayed |
| EN-010 | Energy simulation | P2 | Model validation completed before release |
| EN-011 | Reports | P1 | Traceable summaries and source ranges |
| EN-012 | Device adapters | P1 | Hardware connected through documented interfaces |

## Measurement contract
Every measurement has a unique ID, organisation and asset IDs, metric, numeric value, explicit unit, measured-at time, received-at time where available, source/device identity and quality metadata. Preserve raw input and record conversions. Evaluate UCUM or another controlled unit vocabulary; never infer units from metric names.

## Engineering calculations
For a single-phase sinusoidal AC system: real power P = V_rms × I_rms × cos(phi); apparent power S = V_rms × I_rms; reactive power magnitude Q = V_rms × I_rms × sin(phi). Energy is the integral of power over a specified interval. These assumptions do not cover every waveform or three-phase condition. Use the appropriate model for distorted waveforms and unbalanced systems.

Every derived result records its input IDs, method/version, units, assumptions and provenance. Clearly distinguish measured, calculated, estimated and simulated values.

## Non-functional requirements
- Offline usability for core read/write workflows.
- No silent loss of acknowledged local records.
- Idempotent synchronization and explicit conflict reporting.
- Tenant isolation and server-side authorization.
- Backups and demonstrated restoration.
- Structured logs, health checks and sync-failure visibility.
- Keyboard accessibility, readable contrast and clear error states.
- Documented retention, export, correction and deletion policies.
- Performance targets measured on named hardware and datasets.

## Safety boundary
Initial releases support monitoring, analysis, planning and human-coordinated maintenance. They do not autonomously control safety-critical electrical infrastructure. Any future control feature requires a separate safety case, hazard analysis, authorization and validated safeguards.