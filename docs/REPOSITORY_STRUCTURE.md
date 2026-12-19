# Repository Structure

## Strategy
Use one monorepo named venus-msingi during the founding and early product stages. This keeps shared contracts, clients, tests and documentation coordinated. Split repositories only for concrete access-control, team or release reasons.

## Intended layout
```text
venus-msingi/
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
├── .env.example
├── pyproject.toml
├── package.json
├── pnpm-workspace.yaml
├── docs/
│   ├── FOUNDING_BLUEPRINT.md
│   ├── PRODUCT_SPECIFICATION.md
│   ├── ARCHITECTURE.md
│   ├── REPOSITORY_STRUCTURE.md
│   ├── DEVELOPMENT_WORKFLOW.md
│   ├── ROADMAP.md
│   ├── VALIDATION.md
│   ├── RISK_REGISTER.md
│   └── ADR/
├── apps/
│   ├── web/
│   ├── desktop/
│   └── android/
├── core/
│   ├── identity/ organisations/ assets/ reality_graph/
│   ├── events/ measurements/ evidence/ synchronisation/
│   ├── workflows/ integrations/ audit/
├── engines/
│   ├── analytics/ simulation/ prediction/ geospatial/ ai/ reporting/
├── products/
│   └── energy/
│       ├── domain/ calculations/ monitoring/ equipment/ simulation/ reporting/
├── services/
│   ├── api/ sync_worker/ device_gateway/ background_jobs/
├── packages/
│   ├── shared_types/ api_client/ ui/ design_system/ schemas/
├── infrastructure/
│   ├── docker/ database/ migrations/ monitoring/ deployment/
├── tests/
│   ├── unit/ integration/ contract/ system/ offline/ performance/ security/
└── scripts/
    ├── setup/ development/ database/ release/
```

The top-level module directories and planned subdirectories are currently present as a scaffold using `.gitkeep` marker files. These markers reserve locations only; they are not implementations. Replace each marker with real code, tests and local documentation as its milestone begins.

## Responsibilities
- apps: user-facing applications and packaging only.
- core: foundational domain rules; no UI framework dependencies.
- engines: reusable computational capabilities with typed inputs/outputs.
- products/energy: energy-specific domain rules depending on Core interfaces.
- services: API composition, process entry points and workers.
- packages: shared schemas, generated clients and reusable UI primitives.
- infrastructure: deployment, migrations and operational configuration.
- tests: cross-module and system tests; unit tests may live beside modules.
- docs: specifications and decision records.
- scripts: repeatable setup and release automation.

## Dependency direction
Apps use APIs/use cases through typed contracts. Services compose Core modules. Product modules depend on Core interfaces. Engines do not import UI code. Core does not depend on Msingi Energy or a specific frontend. Avoid circular imports and direct cross-module database access.

## Conventions
Python uses snake_case and type hints. TypeScript uses strict mode. Database migrations are versioned. API resources are plural and versioned. ADRs use NNNN-short-title.md. Split modules or repositories only when a clear boundary and reason exist.