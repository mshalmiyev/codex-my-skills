---
name: audit-doc-drift
description: Deeply audit a repository for drift between code, configuration, tests, generated artifacts, and documentation. Use when Codex is asked to fully review a codebase against its docs, detect stale or missing documentation, fix minimal documentation/code drift directly, or create and update roadmap tasks for significant drift using the user's numbered docs roadmap convention.
---

# Audit Doc Drift

Perform an evidence-based drift audit between what the repository does and what its documentation says it does. Prefer small direct fixes for low-risk drift. For significant drift, create or update roadmap task files before attempting broad changes.

## Workflow

1. Establish repo context:
   - Run `git status --short` and note unrelated user changes without reverting them.
   - Inspect the root README, package manifests, configs, scripts, tests, source folders, SQL, notebooks, dashboards, and existing docs.
   - Identify the repo type: model, data platform, analytics/reporting, app/UI, library/tool, or mixed.
   - Identify the canonical docs structure. If the repo follows the user's standard, expect numbered docs under `docs/` and roadmap files under `docs/05 - roadmap/`.

2. Build an evidence map:
   - Code behavior: public APIs, CLIs, commands, data contracts, configs, schemas, model behavior, dashboards, tests, and generated outputs.
   - Documentation claims: README, user docs, developer docs, governance docs, operations runbooks, roadmap, theory notes, white papers, and handoffs.
   - Test/operation evidence: available test commands, quality gates, smoke tests, sample outputs, or documented validations.

3. Compare implementation against documentation:
   - Find docs that describe removed, renamed, or changed behavior.
   - Find implemented behavior missing from docs.
   - Find commands, paths, config names, schemas, output tables, screenshots, or runbooks that no longer match the repo.
   - Find roadmap items marked complete without evidence, or completed work still shown as in flight.
   - Find governance, ownership, production-readiness, or validation claims that are stronger than the repo evidence supports.

4. Classify drift:
   - Minimal drift: small wording, links, paths, commands, table names, file locations, README/doc index updates, or obvious typo-level stale claims.
   - Moderate drift: several docs need coordinated updates, but the behavior is clear and changes are bounded.
   - Significant drift: architecture, contracts, model behavior, workflows, governance boundaries, output semantics, roadmap status, or operating procedures have changed enough that a broader review/update is needed.

5. Act based on classification:
   - Minimal drift: fix directly.
   - Moderate drift: fix directly only when the affected docs and tests are clear; otherwise create a roadmap task.
   - Significant drift: create or update a roadmap task first, with detailed findings and an implementation plan. Do not perform broad rewrites unless the user explicitly asks for that scope.

6. Validate:
   - Re-run doc link checks, tests, or focused validation commands when available and proportional.
   - If validation cannot run, state why and what remains unverified.

## Direct Fix Rules

Directly fix drift when all are true:

- The correct state is evident from source code, config, tests, or checked-in artifacts.
- The edit is localized and low risk.
- The change does not require deciding a new architecture, policy, or roadmap direction.
- The change does not invent validation, ownership, completion, or production readiness.

Good direct fixes include:

- Updating command examples after CLI argument changes.
- Fixing moved file or folder links.
- Adding a missing implemented output field to a user/developer doc.
- Updating a docs folder map.
- Moving a roadmap item from in flight to completed only when closeout evidence is present.
- Marking an unsupported claim as `TBD` or narrowing it to match evidence.

## Roadmap Task Rules

Create or update a roadmap task when drift is too broad for a safe direct fix.

Use the user's numbered docs convention when present:

```text
docs/05 - roadmap/README.md
docs/05 - roadmap/in-progress/<task-name>.md
docs/05 - roadmap/completed/<task-name>.md
```

If the repo has a different roadmap structure, follow the local convention. If no roadmap exists, create the minimal roadmap structure only if the user asked for actionable tracking; otherwise report the recommendation.

For significant drift, create an in-progress task with:

- `# Task Name`
- `## Status`
- `## Problem`
- `## Drift Findings`
- `## Scope`
- `## Approach`
- `## Candidate Files`
- `## Acceptance Criteria`
- `## Validation Plan`
- `## Notes`

Update `docs/05 - roadmap/README.md` with a row in `Tasks In Flight` that links to the task file.

If a matching task already exists, update it rather than creating a duplicate. Add new findings, revise scope, and update the validation plan.

## Severity Heuristics

Treat drift as significant when it affects:

- repo purpose, ownership, or sibling-repo boundaries
- data contracts, schemas, semantic layers, or publish bundle shapes
- model methodology, assumptions, limitations, or output interpretation
- public APIs or manager-repo integration contracts
- operations runbooks, deployment, refresh, or production-readiness claims
- governance controls, validation evidence, auditability, or lineage
- multiple numbered docs sections across users, developers, governance, operations, roadmap, or theory

Treat drift as minimal when it is mostly:

- stale links
- renamed files or commands
- small examples
- local docs index updates
- missing references to a clearly implemented feature

## Anti-Invention Rules

- Do not invent business decisions, owners, controls, approvals, completion evidence, production status, SLAs, or methodology.
- Prefer "not documented yet" or `TBD` over plausible but unsupported claims.
- Distinguish implementation evidence from inference.
- Do not mark roadmap tasks completed without closeout evidence such as tests, docs, commit history, output artifacts, or explicit user instruction.
- Do not change code to match stale docs unless the user explicitly wants docs treated as the source of truth.

## Relationship To Create Repo Docs

If the repo lacks a usable docs structure, use or recommend `$create-repo-docs` before a large drift audit. If docs already exist, do not re-scaffold them; update them surgically.

## Final Response

Report:

- whether drift was minimal, moderate, or significant
- what was fixed directly
- what roadmap task was created or updated
- validation commands run and results
- remaining `TBD` or unresolved areas
