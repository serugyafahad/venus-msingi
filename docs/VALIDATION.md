# Validation and Quality Strategy

## Purpose
Prove software correctness, engineering validity within stated limits and measurable customer value.

## Test layers
| Layer | Coverage |
|---|---|
| Unit | Domain rules, validation, calculations and state transitions |
| Integration | API, database and module boundaries |
| Contract | OpenAPI schemas and client/server compatibility |
| System | Complete user workflows |
| Offline | Local reads/writes, restart and queued changes |
| Synchronization | Retries, duplicate delivery, partial failure and conflicts |
| Security | Authentication, authorization, tenant isolation and input validation |
| Performance | Defined workloads on documented hardware |
| Recovery | Backup restoration and interrupted-operation recovery |
| Acceptance | Customer and operator workflows |

## Engineering validation
Energy calculations must be checked against independently calculated reference cases and suitable published references. Test boundary conditions, units, sign conventions, invalid inputs, missing data and numerical tolerances. State whether values are RMS, phase count, waveform assumptions and power-factor convention.

Simulation validation includes qualified engineering review, dimensional consistency, boundary cases, independent benchmark cases, sensitivity analysis, numerical stability and versioned model/input provenance.

Prediction validation reports dataset period, leakage controls, baseline comparison, error metrics, uncertainty and failure modes. Never market a forecast as certainty.

## Data quality
Track missing, duplicate, out-of-range and stale readings; source identity; clock drift; calibration status where available; transformations and unit conversions. Dashboards show freshness and gaps rather than silently filling them.

## Offline test matrix
Test airplane mode, connection loss during write, app close with queued records, repeated upload after timeout, duplicate event delivery, incorrect device clock, concurrent edits, server rejection, partial attachment upload and schema upgrade with pending changes. Expected outcome: no silent loss or duplication; conflicts are explicit and recoverable.

## Security validation
Before pilot: threat model, tenant isolation tests, authorization tests, dependency and secret scanning, backup encryption and restore, session revocation, audit review and incident response procedure.

## Pilot validation
Record a baseline before deployment. Agree measurable outcomes such as data visibility, fault response time, missing-data rate, maintenance time and verified financial impact. Do not claim savings without a defensible baseline and method.

## Release evidence
Retain test results, environment/versions, benchmark datasets, limitations, acceptance sign-off and linked requirements/issues. A green build alone is not proof of engineering correctness or customer value.