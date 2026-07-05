---
name: model-methodology-review
description: Review financial, actuarial, analytical, or modeling methodology for appropriateness, assumptions, limitations, validation, controls, and production readiness. Use when Codex is asked to review projection logic, valuation, scenario handling, attribution, risk/capital/yield/duration methods, model simplifications, or what belongs in theory versus code/docs.
---

# Model Methodology Review

Review the modeling approach as a methodology/control problem, not just a code problem. Explain what is acceptable for prototype, insurer-grade review, and production-grade modeling.

## Workflow

1. Understand model purpose:
   - intended decision or use case
   - asset/product/domain coverage
   - input data available
   - output consumers
   - required auditability

2. Read model evidence:
   - theory/methodology docs
   - README and governance docs
   - model source code
   - assumptions/configs
   - tests and sample outputs
   - validation/runbooks

3. Assess methodology:
   - formulas and cashflow mechanics
   - calibration and valuation basis
   - scenario and override design
   - default/recovery/prepayment/expense assumptions
   - duration/yield/spread/capital/credit metrics
   - attribution or decomposition logic
   - limits by asset class or data depth

4. Assess controls:
   - input validation
   - reasonability checks
   - tie-outs
   - sensitivity tests
   - benchmark/backtest potential
   - model limitations and non-modeled assets
   - reproducibility and lineage

5. Recommend improvements:
   - quick methodology clarification
   - validation/tie-out additions
   - theory documentation
   - assumption governance
   - model extension roadmap
   - production-grade challenger methods

## Review Standard

Classify findings as:

- Prototype acceptable: fine for demo or architecture exploration.
- Review-ready gap: should be addressed before stakeholder/model governance review.
- Production-grade gap: needed for production reliance or controlled reporting.

## Guardrails

- Do not pretend simplified models are production-grade.
- Do not overbuild complex methods before input quality supports them.
- Do not bury limitations; make them explicit and useful.
- Distinguish deterministic projection, scenario analysis, stochastic simulation, and causal inference.
- Recommend `theory/` updates for durable conceptual content.

## Final Response

Provide:

- methodology readout
- biggest assumptions/simplifications
- validation gaps
- recommended next methodology improvements
- what is acceptable for current repo maturity
