---
name: review-repo-strategy
description: Step back and assess whether a repository is solving the right problem in the right way. Use when Codex is asked for a 10,000-foot review, simpler architecture, better modeling/analytics methods, alternative approaches, whether the user is overthinking, or whether techniques such as PCA, clustering, factor models, dimensionality reduction, semantic layers, or different repo boundaries would be more appropriate.
---

# Review Repo Strategy

Assess the repository at the problem-solving level, not just the code level. Look for simpler approaches, better abstractions, better analytical methods, missing baselines, over-engineering, under-engineering, and repo-boundary mismatches.

## Review Mode

Default to analysis and recommendations. Do not rewrite the repo unless the user explicitly asks. When recommending major changes, separate "try next" experiments from "commit to this architecture" decisions.

## Workflow

1. Understand the mission:
   - Read README, docs, roadmap, theory/methodology notes, package metadata, core source modules, scripts, configs, tests, and sample outputs.
   - Identify the user, decision, workflow, data inputs, outputs, and success criteria.
   - State the repo's apparent job in one or two sentences before critiquing it.

2. Identify the current approach:
   - Architecture: data flow, modules, storage, APIs, UI, orchestration, repo boundaries.
   - Methodology: formulas, analytics, model assumptions, statistical methods, validation strategy.
   - Operating model: how users run it, review it, trust it, and extend it.

3. Look for strategic issues:
   - over-engineering: too many layers, abstractions, configs, docs, or repos for the current problem
   - under-engineering: missing validation, missing baseline, unclear data contracts, no tests, no reproducibility
   - method mismatch: using simple correlations when factor analysis/PCA/clustering/regression/backtesting would better answer the question, or using complex methods when simple summaries are enough
   - boundary mismatch: repo owns work that belongs in platform/model/analytics/dashboard/scenario services
   - output mismatch: outputs are not decision-ready, not auditable, or not roll-up safe
   - trust gap: no tie-outs, holdouts, sensitivity checks, residual diagnostics, or explainability
   - user workflow friction: too hard to run, validate, interpret, or maintain

4. Compare alternatives:
   - Name the current approach.
   - Give 2-4 better or simpler alternatives when appropriate.
   - Explain tradeoffs: complexity, accuracy, auditability, maintainability, data requirements, and speed to value.
   - Recommend one next move, not a sprawling wish list.

5. Suggest experiments:
   - Prefer small proof-of-value experiments before major rewrites.
   - For analytics/modeling repos, suggest baselines and challenger methods where relevant.
   - For platform repos, suggest contract, lineage, semantic layer, or workflow simplifications.
   - For UI/reporting repos, suggest user workflow and metric-readiness improvements.

## Analytical Method Prompts

Consider these when relevant, but do not force them:

- PCA or factor analysis for many correlated risk/market/asset metrics.
- Clustering or segmentation for natural portfolio groupings.
- Regression or generalized linear models for driver attribution when assumptions fit.
- Time-series backtesting or walk-forward validation for forecasts.
- Sensitivity/scenario analysis for model robustness.
- Dimensionality reduction before dashboards with too many slicers/measures.
- Causal caution when the repo only supports descriptive co-movement.
- Simple baselines before complex models.

## Recommendation Format

Use this shape:

```text
Current read:
What the repo appears to be doing.

Main concern:
The highest-leverage issue or opportunity.

Better path:
Recommended approach and why.

Alternatives considered:
Short tradeoff list.

Next experiment:
Small concrete step to test the recommendation.

Do not do yet:
Work that is tempting but premature.
```

## Guardrails

- Be candid, but do not dismiss the repo's current value.
- Do not recommend advanced methods just to sound sophisticated.
- Do not ignore governance, auditability, reproducibility, and explainability in financial/modeling repos.
- Do not suggest major rewrites without a migration path.
- Distinguish "this is probably better" from "this is proven better."
- If current code/docs are insufficient to judge, say what evidence is missing.

## Final Response

Include:

- concise diagnosis
- strongest recommendation
- 2-4 alternatives or experiments
- what to stop doing or defer
- what evidence would change the recommendation
