# Documentation Patterns

Use these patterns when creating or reorganizing a repo documentation set.

## Full Structure

```text
docs/
  README.md
  00 - white paper/
    README.md
    white-paper.md
  01 - users/
    README.md
    user-guide.md
  02 - developers/
    README.md
    architecture.md
    repo-map.md
    testing.md
  03 - governance/
    README.md
    repo-boundaries.md
    controls-and-validation.md
  04 - operations/
    README.md
    runbook.md
  05 - roadmap/
    README.md
    in-progress/
      README.md
    completed/
      README.md
```

## Minimum Viable Structure

Use this for a brand-new or small repo when most full-structure files would be empty.

```text
docs/
  README.md
  00 - white paper/
    white-paper.md
  01 - users/
  02 - developers/
    repo-map.md
  03 - governance/
  04 - operations/
  05 - roadmap/
    README.md
    in-progress/
    completed/
```

## Optional Theory Structure

Keep `theory/` outside `docs/`.

```text
theory/
  README.md
  glossary.md
```

Add specific theory files only when the repo justifies them, for example:

```text
theory/
  scenario-generation-theory.md
  attribution-bridge-theory.md
  valuation-and-duration-theory.md
  metric-definitions.md
```

## Roadmap README Template

```markdown
# Roadmap

This file is the status dashboard for repo work. Detailed task writeups live in `in-progress/` and `completed/`.

## Tasks In Flight

| Task | Status | Priority | Owner/Context | Detail |
|------|--------|----------|---------------|--------|
| TBD | In progress | TBD | TBD | [tbd](in-progress/tbd.md) |

## Completed Tasks

| Task | Completed | Evidence | Detail |
|------|-----------|----------|--------|
| TBD | YYYY-MM-DD | TBD | [tbd](completed/tbd.md) |

## Backlog Or Deferred

| Task | Status | Reason Deferred | Notes |
|------|--------|-----------------|-------|
| TBD | Deferred | TBD | TBD |
```

## In-Progress Task Template

```markdown
# Task Name

## Status

In progress.

## Problem

TBD.

## Scope

TBD.

## Approach

TBD.

## Candidate Files

- `TBD`

## Acceptance Criteria

- TBD

## Validation Plan

- TBD

## Notes

TBD.
```

## Completed Task Template

```markdown
# Task Name

## Completed Scope

TBD.

## What Changed

TBD.

## Validation

TBD.

## Closeout Evidence

TBD.

## Deferred Scope

TBD.

## Notes

TBD.
```

## Docs README Required Sections

```markdown
# Documentation

## Start Here

## Folder Map

## Recommended Reading Paths

## What To Update When Changing X

## Theory
```

Omit `Theory` only when no `theory/` branch exists.

## Governance Boundary Prompts

Answer these in `03 - governance/repo-boundaries.md` when relevant:

- What does this repo own?
- What does this repo consume from sibling systems?
- What does this repo produce for sibling systems?
- Which contracts, schemas, metrics, assumptions, or outputs are source-of-truth here?
- What is intentionally out of scope?
- What lineage or audit identifiers must be preserved?

## Operations For Non-Production Repos

If no production runbook exists yet, say so directly and include:

- local setup
- local run or smoke test
- quality gate
- known failure modes
- future operationalization notes
