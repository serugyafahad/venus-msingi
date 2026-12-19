# Development Workflow

## Source of truth
GitHub repository: serugyafahad/venus-msingi. Default branch: main. Specifications and requirements live in docs/. GitHub Issues track work. Merged specifications and code outrank informal planning notes.

## Before implementation
Every task needs a problem statement, user value, requirement IDs, scope/non-goals, acceptance criteria, test plan, dependencies and risks. Inspect existing code and tests before editing.

## Branches and commits
Use short-lived branches: feature/name, fix/name, docs/name or chore/name. Keep main releasable. Avoid force-pushing shared history. Commit format: type(scope): concise description. Examples: feat(core): add asset registration API; test(sync): cover duplicate event delivery; docs(architecture): define local-first flow.

## Implementation loop
1. Read relevant requirements, architecture and existing code.
2. Inspect callers, tests and current repository state.
3. Create/update the issue and acceptance criteria.
4. Implement the smallest coherent change.
5. Add tests for new behaviour and regressions.
6. Run format, lint, type checks and tests.
7. Review security, data migration and compatibility impacts.
8. Update docs and changelog where appropriate.
9. Commit and push.
10. Review the actual diff and CI results.
11. Merge only when checks and acceptance criteria pass.
12. Update status based on evidence.

## Preserve working functionality
Identify affected callers and existing behaviour. Add regression tests. Avoid broad rewrites without migration plans. Never replace working code solely to make architecture look cleaner.

## Definition of Done
Acceptance criteria pass; tests cover new behaviour; format/lint/type checks pass where configured; tenant/security boundaries are considered; errors are handled; documentation is current; no secrets/customer data are committed; CI passes; known limitations are stated.

## CI layers
Add progressively: repository hygiene; Python checks; TypeScript checks; API/database integration; frontend build and end-to-end; security/dependency scanning. Do not claim to test platforms that are not configured.

## Releases
Use semantic versioning when releases begin. Tag only tested commits. Release notes list supported platforms, known limitations, migration notes and verification status.

## Status vocabulary
Planned, In progress, Implemented, Tested, Verified, Released and Production-ready have distinct meanings. Code existing is not proof of verification.

## AI coding tools
AI output is a proposal. The developer must inspect diffs, verify APIs, review dependency licences, run tests and check security/numerical logic. Never provide credentials to prompts or mark work complete without evidence.