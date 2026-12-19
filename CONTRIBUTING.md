# Contributing to Venus Msingi

The repository is in founding and early implementation stage.

## Before starting
1. Read README and relevant docs.
2. Check issues and current branch state.
3. Confirm requirement and acceptance criteria.
4. Ask before introducing a new framework, database or architectural dependency.

## Changes
- Keep changes focused and reviewable.
- Preserve existing behaviour unless change is approved.
- Add tests for new behaviour and regressions.
- Update docs when contracts, setup or behaviour change.
- Never commit secrets, private keys, customer data or local environments.
- Avoid generated binaries and unnecessary build artifacts.

## Pull requests
Include problem, motivation, implementation summary, requirement IDs, tests/results, migration/security/performance implications and known limitations.

## Standards
Python uses type hints and clear domain boundaries. TypeScript uses strict typing. Measurements always carry units and provenance. API changes are documented and versioned. AI-generated code is reviewed and tested. Safety-critical behaviour requires engineering review.

## Definition of Done
Acceptance criteria pass, tests pass, docs are current, security implications are addressed and CI is green. Never mark work verified without evidence.