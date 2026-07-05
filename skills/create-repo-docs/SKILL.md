---
name: create-repo-docs
description: Create or reorganize a repo documentation system using the user's numbered workspace convention. Use when Codex needs to add a new docs folder, standardize existing repo docs, create documentation hubs, write starter white paper, user, developer, governance, operations, roadmap, or optional theory materials, or set up roadmap task files with in-progress and completed subfolders.
---

# Create Repo Docs

Create a numbered documentation structure for a repository that matches the user's asset modeling workspace style: audience-aware, governance-conscious, practical for future AI handoff, and easy to navigate.

For concrete starter structures and roadmap examples, read `references/doc-patterns.md` when creating files or when the repo type is unclear.

## Workflow

1. Inspect the repo before creating docs:
   - Read the root README, package files, scripts, tests, configs, SQL, notebooks, UI files, and existing docs if present.
   - Identify the repo's purpose, primary users, operating workflows, governance boundaries, and open roadmap themes.
   - Preserve existing documentation content unless the user explicitly asks for a rewrite.

2. Classify the repo before choosing depth:
   - Model repo: emphasize `theory/`, assumptions, methodology, limitations, controls, and validation.
   - Data platform repo: emphasize contracts, lineage, schemas, ingestion, operations, and governance boundaries.
   - Analytics/reporting repo: emphasize metric definitions, semantic layer, report catalog, source/result contracts, and dashboard handoff.
   - App/UI repo: emphasize user workflows, developer setup, runtime/deployment, configuration, and release operations.
   - General library/tool repo: emphasize public API, examples, testing, extension rules, and compatibility.

3. Use the standard numbered docs order:

```text
docs/
  README.md
  00 - white paper/
  01 - users/
  02 - developers/
  03 - governance/
  04 - operations/
  05 - roadmap/
```

4. Add only one optional non-docs theory branch when the repo needs deeper domain reasoning:

```text
theory/
  README.md
```

Use `theory/` for detailed conceptual, mathematical, financial, actuarial, modeling, analytical, or product theory behind what the repo accomplishes. Do not put `theory/` under `docs/`. Keep runnable instructions, governance, and operating procedures in `docs/`.

5. Choose full or minimum viable docs:
   - Use full docs for mature repos, multi-user repos, governed repos, model/data repos, or repos likely to be resumed by future AI sessions.
   - Use minimum viable docs for a brand-new or tiny repo when the full tree would create mostly empty files.

6. Create docs that are useful on day one. Avoid empty placeholders. Each file should contain repo-specific content inferred from the codebase and clearly mark unknowns as `TBD`.

7. Link across documents with relative links. Make `docs/README.md` the navigation hub and include recommended reading paths.

## Required Structure

Create these files by default for a full docs setup:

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

If the repo already uses underscores, lowercase folder names, or another naming style, still prefer the numbered folder convention above unless the user asks to preserve the old layout.

For minimum viable docs, create the folder structure but only populate:

```text
docs/
  README.md
  00 - white paper/
    white-paper.md
  02 - developers/
    repo-map.md
  05 - roadmap/
    README.md
    in-progress/
    completed/
```

Add the other files when there is enough known substance to make them useful.

## Document Intent

- `docs/README.md`: documentation hub, folder map, reading paths for new users, developers, governance reviewers, operators, and sponsors, plus "what to update when changing X" guidance.
- `00 - white paper/white-paper.md`: business/problem narrative, repo purpose, capabilities, non-goals, strategic value, and recommendation.
- `01 - users/user-guide.md`: primary workflows, expected inputs/outputs, common commands, common questions, and "what good looks like."
- `02 - developers/architecture.md`: design intent, major modules, data flow, extension rules, integration points, and implementation boundaries.
- `02 - developers/repo-map.md`: where important code, configs, scripts, tests, data, and docs live.
- `02 - developers/testing.md`: canonical local test/quality commands, useful focused test scopes, and behavior to update when changes are made.
- `03 - governance/repo-boundaries.md`: what the repo owns, what sibling systems own, integration boundaries, lineage expectations, and decision rules.
- `03 - governance/controls-and-validation.md`: validation checks, review expectations, quality gates, data/model controls, and failure modes.
- `04 - operations/runbook.md`: install/setup, normal run flow, refresh/deploy commands, troubleshooting, and post-run checks.
- `05 - roadmap/README.md`: one roadmap index with simple tables for tasks in flight and completed tasks.
- `theory/README.md`: conceptual foundation, formulas, domain assumptions, definitions, and deeper reasoning when needed.

## Navigation Hub Requirements

`docs/README.md` must include:

- `Start Here`: shortest path for a new reader.
- `Folder Map`: what each numbered folder is for.
- `Recommended Reading Paths`: at least user, developer, governance/operator, and sponsor paths when relevant.
- `What To Update When Changing X`: practical maintenance map, such as contracts, APIs, model behavior, config, tests, dashboards, or operations.
- `Theory`: a link to `../theory/README.md` if the theory branch exists.

## Roadmap Convention

Keep roadmap status centralized in one file:

```text
docs/05 - roadmap/README.md
```

That file must contain simple tables:

```markdown
## Tasks In Flight

| Task | Status | Priority | Owner/Context | Detail |
|------|--------|----------|---------------|--------|
| Example task | In progress | P1 | TBD | [example-task](in-progress/example-task.md) |

## Completed Tasks

| Task | Completed | Evidence | Detail |
|------|-----------|----------|--------|
| Example completed task | YYYY-MM-DD | Tests/docs/notes | [example-completed-task](completed/example-completed-task.md) |
```

Put detailed task writeups in subfolders:

```text
docs/05 - roadmap/in-progress/task-name.md
docs/05 - roadmap/completed/task-name.md
```

For in-progress task files, include:

- `# Task Name`
- `## Status`
- `## Problem`
- `## Scope`
- `## Approach`
- `## Candidate Files`
- `## Acceptance Criteria`
- `## Validation Plan`
- `## Notes`

For completed task files, include:

- `# Task Name`
- `## Completed Scope`
- `## What Changed`
- `## Validation`
- `## Closeout Evidence`
- `## Deferred Scope`
- `## Notes`

Do not scatter roadmap status across many index files. Individual task files explain details; the roadmap README remains the status dashboard.

## Boundary And Governance Rules

- Include a `Sibling Repo Boundaries` section in governance docs when the repo participates in a workspace of platform, model, analytics, dashboard, or scenario-generation repos.
- State what this repo owns, consumes, produces, and intentionally does not own.
- Identify source-of-truth locations for contracts, schemas, metrics, assumptions, run metadata, and generated outputs.
- Do not invent governance decisions, controls, owners, compliance requirements, model approvals, or production SLAs. Mark uncertain items as `TBD` and explain what evidence would resolve them.

## Operations Rule

Keep `04 - operations/` in the standard structure, but do not force a fake production runbook. If the repo has no production operation path yet, make `runbook.md` say that clearly and focus on local setup, quality checks, smoke tests, known failure modes, and future operationalization notes.

## Theory Branch

Create `theory/` only when the repo needs durable reasoning beyond normal documentation, such as:

- economic scenario generation theory
- asset/liability projection theory
- attribution math and bridge decomposition
- yield, spread, duration, valuation, or capital methodology
- semantic layer or dashboard metric theory
- domain assumptions that should not be mixed with runbooks

Suggested structure:

```text
theory/
  README.md
  glossary.md
```

Add more files only when the repo clearly needs them. Link from `docs/README.md` to `../theory/README.md` under a "Theory" or "Conceptual Foundation" note.

Do not let `theory/` become a miscellaneous notes folder. Keep it for durable intellectual content, formulas, definitions, assumptions, and domain reasoning that should outlive implementation churn.

## Style Rules

- Use title case headings.
- Prefer short sections with practical bullets.
- Include commands in fenced code blocks.
- Use relative markdown links.
- Keep file names lowercase with hyphens.
- Make ownership boundaries explicit.
- Include non-goals when they prevent repo sprawl.
- Mark uncertain inferred content as `TBD` rather than inventing precision.
- Never invent roadmap completion, validation evidence, production readiness, ownership, or methodology that cannot be inferred from repo evidence.
- Avoid giant docs on the first pass. Create useful starter docs that can evolve.

## Final Check

Before finishing:

1. Confirm every linked file exists.
2. Confirm `docs/README.md` reflects the actual folder map.
3. Confirm the roadmap README links to all individual roadmap task files.
4. Confirm `theory/` is outside `docs/` if created.
5. Summarize created or reorganized files and any `TBD` items left for the user.
