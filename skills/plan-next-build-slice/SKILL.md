---
name: plan-next-build-slice
description: Choose the next focused implementation slice for a repository. Use when Codex is asked what to build next, how to break a roadmap into actionable work, how to sequence MVP-to-production maturity, or how to turn broad repo goals into a small task with acceptance criteria and validation.
---

# Plan Next Build Slice

Turn a broad repo direction into the next useful, bounded build slice. Optimize for momentum, validation, and avoiding sprawling rewrites.

## Workflow

1. Read the repo context:
   - `git status --short`
   - root README
   - docs/roadmap/theory/governance notes
   - package metadata, source layout, tests, scripts, configs, sample data

2. Identify the current maturity stage:
   - prototype/MVP
   - MVP-plus with tests
   - integration hardening
   - governance/control hardening
   - reporting/dashboard layer
   - production-readiness cleanup

3. Build a candidate list:
   - user-facing value
   - risk reduction
   - contract/schema readiness
   - test and validation coverage
   - documentation/governance gaps
   - integration with sibling repos

4. Pick one recommended slice:
   - small enough for one focused session
   - easy to validate
   - aligned to current repo boundaries
   - not dependent on too many unresolved decisions

5. Produce an implementation-ready task:
   - problem
   - scope
   - non-goals
   - candidate files
   - acceptance criteria
   - validation commands
   - documentation updates
   - rollback/defer notes

## Roadmap Handling

If the repo uses the user's numbered docs convention, optionally create or update:

```text
docs/05 - roadmap/README.md
docs/05 - roadmap/in-progress/<task-name>.md
```

Do this only when the user asks to write the plan into the repo or when the session is already editing roadmap files.

## Selection Heuristics

Prefer:

- a thin vertical slice over horizontal infrastructure
- tests around existing behavior before new complexity
- contract clarity before downstream dashboards
- sample fixture realism before production integration
- bounded cleanup before broad refactors
- explicit repo boundaries before adding cross-repo behavior

Defer:

- product polish without stable workflows
- advanced modeling without data/validation depth
- dashboards before metric definitions are roll-up safe
- new abstractions before duplication is painful

## Final Response

Give:

- the recommended next slice
- why this slice beats the alternatives
- the task plan
- validation commands
- what to defer
