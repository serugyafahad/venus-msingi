# Risk Register

Review monthly and whenever scope or deployment changes. Initial qualitative assessment:

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| R-01 | Scope expands before first product works | Critical | Keep Energy as the only initial vertical |
| R-02 | Offline sync loses or duplicates records | Critical | Transactional outbox, idempotency and fault-injection tests |
| R-03 | Incorrect engineering calculations | Critical | Independent references and qualified review |
| R-04 | Security breach exposes infrastructure data | Critical | Threat model, tenant isolation and least privilege |
| R-05 | AI produces unsupported recommendations | High | Provenance, uncertainty and human approval |
| R-06 | Connectivity/electricity constraints | High | Local-first, low-bandwidth and power-aware design |
| R-07 | Incompatible sensor vendors | High | Adapter architecture and documented interfaces |
| R-08 | Weak adoption or willingness to pay | Critical | Interviews, paid pilot tests and measured value |
| R-09 | Hardware/resource use too high | High | Profile on representative low-resource devices |
| R-10 | Team/cost exceeds resources | High | Milestone-based hiring and narrow scope |
| R-11 | Brand/domain/trademark conflict | Medium | Clearance before public launch |
| R-12 | Dependency/license issue | High | Inventory, license review and pinned versions |
| R-13 | Data ownership/retention unclear | High | Contracts and lifecycle policies before production |
| R-14 | Unsafe critical-infrastructure control | Critical | Monitoring-only initial scope; separate safety case for control |
| R-15 | Unverified claims damage credibility | High | Evidence-linked release process and status vocabulary |

Critical risks require an owner and mitigation before the affected release gate. A risk closes only when evidence shows exposure is controlled.