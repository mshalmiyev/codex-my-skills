---
name: build-demo-fixture
description: Create realistic synthetic demo data, sample fixtures, smoke-test bundles, manifests, and expected outputs for repository workflows. Use when Codex is asked to generate sample CSV/JSON/XLSX data, demo portfolios, test bundles, model inputs/outputs, dashboard-ready extracts, or smoke tests that prove a workflow works.
---

# Build Demo Fixture

Create demo fixtures that are realistic enough to test workflows and explain behavior, while clearly synthetic and not mistaken for production data.

## Workflow

1. Discover fixture requirements:
   - contracts/schemas/manifests
   - loaders/validators
   - model or analytics entrypoints
   - expected output tables
   - existing test patterns
   - docs/runbooks

2. Define fixture purpose:
   - smoke test
   - demo walkthrough
   - contract validation
   - dashboard prototype
   - edge-case regression
   - cross-repo publish/ingestion handoff

3. Design data:
   - stable IDs and keys
   - plausible categories and values
   - enough rows to exercise grouping/joins
   - edge cases: missing optional fields, zero denominators, new/dropped records, scenario shocks
   - clear valuation/as-of/run dates
   - lineage identifiers when relevant

4. Implement fixture:
   - prefer deterministic generators for larger fixtures
   - keep tiny fixtures hand-readable
   - write expected outputs when feasible
   - add smoke/regression tests
   - update docs describing what the fixture proves

## Quality Rules

- Synthetic data must be obviously fake.
- Preserve referential integrity across files.
- Do not generate random data without a fixed seed.
- Avoid toy data that only tests the happy path.
- Include denominators/numerators for weighted metrics.
- Keep sample size proportional to the workflow.
- Do not check in large generated files unless the repo already has that pattern.

## Validation

Run the smallest command that proves the fixture:

- unit test
- smoke CLI
- loader validation
- schema check
- sample export
- dashboard query check

## Final Response

Report:

- files created or changed
- what workflow the fixture proves
- edge cases included
- validation run
- limitations of the demo data
