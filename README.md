# Venus Msingi

**Intelligence for the physical world.**

Venus Msingi is an independent software venture building an offline-first, interoperable intelligence platform for understanding, monitoring, analysing, simulating and coordinating physical infrastructure.

Its first commercial application is **Msingi Energy**, focused on energy and infrastructure intelligence. The long-term platform, **Msingi Core**, is designed to support additional physical-world domains without rebuilding the foundational capabilities.

> **Project status:** Founding / specification stage. The architecture, requirements and roadmap are documented; implementation and validation must be tracked separately. No feature should be described as implemented until it exists and passes its acceptance tests.

## Start here

1. [Founding blueprint](docs/FOUNDING_BLUEPRINT.md) — vision, scope, principles and governance.
2. [Product specification](docs/PRODUCT_SPECIFICATION.md) — functional and non-functional requirements.
3. [Architecture](docs/ARCHITECTURE.md) — system boundaries, technology choices, data model and offline-first design.
4. [Repository structure](docs/REPOSITORY_STRUCTURE.md) — folder responsibilities and module boundaries.
5. [Development workflow](docs/DEVELOPMENT_WORKFLOW.md) — how work is planned, implemented, tested, reviewed and released.
6. [Roadmap](docs/ROADMAP.md) — milestones, release gates and first implementation plan.
7. [Validation strategy](docs/VALIDATION.md) — software, engineering, security and pilot validation.
8. [Risk register](docs/RISK_REGISTER.md) — known project and technical risks.
9. [Architecture decisions](docs/ADR/0001-modular-monolith.md) — initial recorded architectural decisions.

## Product family

| Product | Purpose | Status |
|---|---|---|
| Msingi Core | Shared identity, asset, relationship, event, measurement, sync and workflow foundation | First priority |
| Msingi Energy | Energy monitoring, analysis and simulation | Initial application |
| Msingi Water | Water infrastructure intelligence | Future direction |
| Msingi Agriculture | Agricultural and environmental intelligence | Future direction |
| Msingi Health | Healthcare infrastructure intelligence | Future direction |
| Msingi City | Urban infrastructure intelligence | Future direction |
| Msingi Developer | APIs, SDKs and integration tooling | Future direction |

Future products are strategic possibilities, not current delivery commitments.

## Platforms

- Windows desktop
- Web
- Android

The initial strategy is a shared TypeScript user experience, packaged for desktop and Android, backed by a Python API and shared domain contracts. Platform choices remain subject to feasibility tests and recorded architecture decisions.

## First milestone

**M1 — Msingi Core Foundation.** Deliver a reproducible development environment, backend and database foundation, organisation and asset records, asset relationships, event and measurement records, a basic web interface, API documentation and automated tests. The acceptance demonstration is described in [the roadmap](docs/ROADMAP.md).

## Project status and working rules

- The `main` branch must remain buildable and documented.
- Work is delivered in small, reviewable changes.
- Requirements have IDs and acceptance criteria.
- Every important architectural decision is recorded in `docs/ADR/`.
- Tests are required for new functionality and bug fixes.
- Preserve existing working functionality; avoid unrelated rewrites.
- Keep secrets, credentials, customer data and private keys out of Git.
- Distinguish **planned**, **implemented**, **tested**, **verified** and **production-ready** functionality.
- Safety-critical control remains under validated engineering rules and authorized human control.

## Repository map

See [Repository Structure](docs/REPOSITORY_STRUCTURE.md). The folder scaffold is present with `.gitkeep` markers; these markers reserve planned module locations and do not mean those modules have been implemented.

## License and ownership

This repository is the source of truth for the Venus Msingi project. A commercial licensing and intellectual-property policy must be confirmed before external distribution. Until a license is deliberately selected and added, do not assume the source is open-source or that third parties have redistribution rights.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [Development Workflow](docs/DEVELOPMENT_WORKFLOW.md) before submitting changes.

## Security

See [SECURITY.md](SECURITY.md) for vulnerability reporting and sensitive-data handling.
