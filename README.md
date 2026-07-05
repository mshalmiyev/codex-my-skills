# Codex My Skills

Personal Codex plugin containing reusable skills for repository documentation, drift audits, code review, and strategic repo review.

## Skills

- `create-repo-docs`: Create or reorganize a numbered documentation structure for a repo.
- `audit-doc-drift`: Review implementation versus documentation and fix or roadmap drift.
- `review-code-errors`: Perform a defect-focused code review for bugs and correctness risks.
- `review-repo-strategy`: Step back and assess whether the repo is solving the problem the best way.
- `plan-next-build-slice`: Choose the next focused implementation slice from a roadmap or broad repo goal.
- `design-data-contract`: Design governed contracts, schemas, manifests, metrics, and cross-repo data handoffs.
- `model-methodology-review`: Review modeling methodology, assumptions, validation, and controls.
- `build-demo-fixture`: Create realistic synthetic demo data, sample fixtures, and smoke-test bundles.
- `prepare-ai-handoff`: Create concise continuation handoffs for future Codex sessions.
- `repo-boundary-review`: Clarify ownership across platform, model, analytics, dashboard, and scenario-generator repos.

## Local Layout

```text
my-skills/
├── .codex-plugin/
│   └── plugin.json
└── skills/
    ├── audit-doc-drift/
    ├── build-demo-fixture/
    ├── create-repo-docs/
    ├── design-data-contract/
    ├── model-methodology-review/
    ├── plan-next-build-slice/
    ├── prepare-ai-handoff/
    ├── repo-boundary-review/
    ├── review-code-errors/
    └── review-repo-strategy/
```

## Usage

After installing or enabling this plugin in Codex, invoke a skill explicitly:

```text
Use $my-skills:create-repo-docs to create the standard numbered documentation structure for this repo.
```

Depending on the Codex environment, skills may also be available without the plugin prefix:

```text
Use $create-repo-docs to create the standard numbered documentation structure for this repo.
```

## Notes

These skills are written for personal repository workflows and may need adaptation before use in another workspace.
