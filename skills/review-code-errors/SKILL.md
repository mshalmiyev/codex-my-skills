---
name: review-code-errors
description: Perform a full repository code review focused on bugs, correctness errors, broken workflows, regressions, edge cases, missing tests, and runtime failures. Use when Codex is asked to pause and review code for errors, audit a session's changes for bugs, check a repo before continuing, or find defects without making broad design recommendations.
---

# Review Code Errors

Review the repository like a senior engineer looking for defects. Prioritize concrete bugs and behavioral risk over style, taste, or architecture preferences.

## Review Mode

Default to review-only unless the user explicitly asks to fix issues. If fixing is requested, fix high-confidence, localized defects first and preserve unrelated user changes.

## Workflow

1. Establish scope:
   - Run `git status --short`.
   - Identify changed files, repo language/framework, test commands, CLIs, configs, and important runtime paths.
   - Read the root README, package metadata, source entrypoints, tests, scripts, and recently changed files.

2. Build execution understanding:
   - Trace main user workflows from entrypoint to storage/network/file outputs.
   - Identify boundary points: parsing, validation, serialization, database queries, file IO, external APIs, concurrency, date/time, numeric logic, and error handling.
   - Read tests to understand intended behavior and gaps.

3. Look for correctness issues:
   - wrong assumptions about input shape, missing validation, bad defaults
   - off-by-one, empty data, null/None, blank string, duplicate, ordering, timezone, path, encoding, or platform-specific failures
   - broken CLI argument handling, config resolution, file discovery, or environment setup
   - SQL/schema mismatch, injection risk, transaction or connection lifecycle problems
   - numeric mistakes, denominator/weighting issues, stale cached values, rounding/sign/unit errors
   - incomplete migrations, inconsistent contracts, broken public API compatibility
   - tests that pass without asserting meaningful behavior

4. Validate when practical:
   - Run focused tests or static checks if they are discoverable and reasonably scoped.
   - Prefer existing repo test helpers.
   - If tests are expensive or environment-dependent, explain what was not run.

## Finding Format

Lead with findings, ordered by severity:

```text
P1 - Short title
File: path:line
Issue: what is wrong
Impact: what breaks or can regress
Evidence: why the code supports this finding
Fix direction: concise suggested fix
```

Use severity:

- `P0`: data loss, security exposure, app cannot start, core workflow fully broken.
- `P1`: likely user-visible bug, incorrect result, failed important workflow, major regression.
- `P2`: edge-case bug, missing validation, weak test coverage around risky behavior.
- `P3`: maintainability issue only if it plausibly hides or causes bugs.

If there are no findings, say that clearly and mention remaining test gaps or residual risk.

## Fixing Rules

When the user asks to fix:

- Make narrow, evidence-backed edits.
- Add or update tests when the fix changes behavior.
- Do not refactor unrelated code.
- Do not update docs unless necessary to explain a behavior change.
- Run focused validation and report results.

## Anti-Noise Rules

- Do not report pure style preferences.
- Do not report theoretical issues without a plausible failure path.
- Do not recommend architecture changes unless they directly prevent a concrete bug.
- Do not bury findings under a long summary.
- Do not claim tests passed unless they actually ran.

## Final Response

Include:

- findings first, ordered by severity
- tests/commands run
- changes made if fixing was requested
- residual risks or untested areas
