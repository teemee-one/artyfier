# AGENTS.md

This file defines how contributors and coding agents should work in the Artyfier repository.

## Mission Context

Artyfier is building an AI identifier app, plugin, and documentation platform centered around a private user ledger and meta-analysis of content consumption.

All implementation should support one or more of these outcomes:
- AI-generated content detection support
- Source credibility and reasoning quality analysis
- Content-linkage and exposure history visibility
- Echo chamber / rabbit hole risk surfacing
- User-goal alignment analysis

## Working Rules

1. Keep changes scoped and incremental.
2. Prefer privacy-preserving defaults.
3. Explain any model-driven output with confidence + rationale fields.
4. Avoid hard-coded policy judgments; represent uncertainty explicitly.
5. Preserve traceability from ledger event -> analysis result -> UI recommendation.
6. Write docs with every feature touching scoring logic.

## Repository Conventions

- Use clear module boundaries:
  - `capture/` for data collection connectors
  - `ledger/` for event storage and provenance
  - `analysis/` for classifiers and risk scoring
  - `advisory/` for recommendation and UX payloads
  - `docs/` for methodology and policy docs
- Keep schemas versioned and documented.
- Add migrations instead of rewriting historical records.

## Security and Privacy Guardrails

- Do not log raw sensitive user content unless explicitly required and consented.
- Hash or fingerprint content where feasible.
- Encrypt data at rest and in transit.
- Provide data export and deletion pathways.
- Require explicit opt-in for cross-device sync.

## Quality Expectations

- Add tests for every scoring or ledger mutation path.
- Include failure cases and confidence calibration checks.
- Add brief architecture notes in docs for non-trivial changes.
- Prefer deterministic behavior in core scoring pipelines where possible.

## Definition of Done (for MVP features)

A task is done when:
- Feature behavior is implemented
- Tests pass locally
- Documentation is updated
- Privacy impact is noted
- Open risks are listed in the PR description
