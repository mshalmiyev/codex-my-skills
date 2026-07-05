---
name: design-data-contract
description: Design or revise governed data contracts, schemas, manifests, metric definitions, publish bundles, semantic-layer fields, and sample data expectations. Use when Codex is asked to add inputs, outputs, assumptions, scenario tables, analytics metrics, lineage fields, or cross-repo data handoffs.
---

# Design Data Contract

Design data contracts that are explicit, auditable, roll-up safe, and usable across platform, model, analytics, and dashboard repos.

## Workflow

1. Establish contract purpose:
   - source system or producer
   - consuming repo/workflow
   - business question or model need
   - required grain and refresh/run cadence

2. Define table/record shape:
   - logical table name
   - schema/domain
   - row grain
   - primary/business keys
   - required vs optional fields
   - allowed null/blank policy
   - units, signs, currencies, date conventions
   - categorical domains and controlled values

3. Define lineage and governance:
   - source-of-truth repo
   - producer and consumer responsibilities
   - snapshot/run/model/scenario identifiers
   - contract version
   - validation rules
   - audit/tie-out fields

4. Define metric behavior:
   - additive, semi-additive, non-additive, or ratio
   - numerator and denominator for weighted measures
   - whether values can be averaged, summed, or must be recomputed
   - scenario/shock dimensions
   - roll-up safety requirements

5. Update implementation plan:
   - config/contract files
   - manifests or bundle specs
   - sample data or fixtures
   - loaders/validators/storage
   - tests
   - docs/governance/roadmap

## Contract Checklist

Every proposed field should have:

- name
- type
- requiredness
- definition
- unit/sign
- allowed values or validation
- source
- example
- downstream use

Every proposed table should have:

- row grain
- keys
- lineage identifiers
- validation strategy
- sample data policy
- owning repo
- consuming repos

## Guardrails

- Do not add fields just because they are convenient for one current calculation.
- Do not mix model outputs into source input contracts unless intentionally staged as outputs.
- Do not store non-additive dashboard metrics without their numerator/denominator or recomputation rule.
- Do not blur ownership between platform, model, analytics, dashboard, and scenario generator repos.
- Mark uncertain definitions as `TBD`; do not invent upstream source availability.

## Final Response

Provide:

- proposed contract/table design
- key fields and definitions
- validation rules
- repo ownership/boundaries
- implementation files to update
- tests and docs to add
