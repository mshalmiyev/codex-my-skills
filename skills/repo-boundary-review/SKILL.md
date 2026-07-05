---
name: repo-boundary-review
description: Review multi-repo architecture boundaries and decide where functionality, contracts, calculations, docs, tests, and outputs should live. Use when Codex is asked whether work belongs in a platform, model, analytics, dashboard, scenario-generator, UI, or knowledge-base repo, or when repo responsibilities are blurring.
---

# Repo Boundary Review

Clarify ownership across related repositories so each repo stays coherent and integrations remain auditable.

## Workflow

1. Map the workspace:
   - sibling repos
   - README/docs/governance boundaries
   - contracts and manifests
   - data producers and consumers
   - CLIs/scripts
   - tests and sample outputs

2. Classify the proposed work:
   - source data ingestion
   - governed contract/schema
   - model calculation
   - assumptions/scenarios
   - attribution/analytics
   - dashboard/semantic layer
   - UI/admin workflow
   - documentation/theory
   - operations/deployment

3. Decide ownership:
   - owning repo
   - consuming repos
   - integration contract
   - data or API boundary
   - validation responsibility
   - documentation location

4. Identify boundary risks:
   - duplicated calculations
   - platform repo becoming a model
   - model repo becoming a warehouse
   - analytics repo inventing source data
   - dashboard repo owning business logic
   - scenario generator mixed with model staging
   - docs split from source of truth

5. Recommend an implementation path:
   - what to build where
   - what contract connects repos
   - what tests prove the handoff
   - what docs/governance pages to update

## Ownership Heuristics

- Platform repos own governed storage, schemas, lineage, ingestion, and source-controlled contracts.
- Model repos own calculations, assumptions, projections, valuation, sensitivities, and model limitations.
- Analytics repos own attribution, segmentation, diagnostics, and result packaging from prepared inputs.
- Dashboard/semantic repos own query shape, measures, visuals, and consumption-ready metric presentation.
- Scenario generator repos own stochastic/economic path generation, calibration, seeds, and path metadata.
- Knowledge-base/docs repos own durable narrative, theory, standards, and cross-repo orientation.

## Guardrails

- Do not move functionality just to make a repo look cleaner if it would break auditability.
- Do not centralize all logic in the platform repo.
- Do not duplicate metric formulas across model, analytics, and dashboard layers without a clear source of truth.
- Prefer explicit contracts over implicit file conventions.
- Make non-goals explicit.

## Final Response

Provide:

- recommended owner repo
- responsibilities by repo
- required contract/API/file handoff
- validation plan
- docs to update
- risks if the boundary is ignored
