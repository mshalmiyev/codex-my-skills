---
name: prepare-ai-handoff
description: Prepare a repository or active coding session for a future Codex session by creating a concise continuation handoff. Use when Codex is asked to pause, summarize current state, write handoff notes, preserve implementation context, capture tests run, document open decisions, or make the next session easy to resume.
---

# Prepare AI Handoff

Create a practical handoff for a future AI session. Capture enough context to resume without rereading the whole repo, but do not dump the entire conversation.

## Workflow

1. Inspect current state:
   - `git status --short`
   - recent diffs
   - current branch
   - changed files
   - relevant docs/roadmap/task files
   - tests or commands run

2. Summarize the work:
   - objective
   - what changed
   - why it changed
   - files touched
   - current behavior
   - validation status

3. Capture open context:
   - unresolved decisions
   - assumptions
   - blockers
   - risks
   - next recommended steps
   - commands to rerun

4. Write or update a handoff artifact when useful:
   - use existing repo convention if present
   - otherwise prefer `docs/06 - ai handoff/` if the repo uses numbered docs
   - otherwise use `docs/handoffs/`
   - if no docs structure exists, ask before creating one unless the user explicitly requested a file

## Handoff Template

```markdown
# Handoff: YYYY-MM-DD

## Objective

## Current State

## Files Changed

## Validation

## Important Decisions

## Open Questions

## Risks

## Recommended Next Steps

## Commands To Rerun
```

## Guardrails

- Do not include secrets, tokens, credentials, or private external data.
- Do not claim tests passed unless they ran.
- Do not overwrite older handoffs unless the user asks.
- Keep handoffs concise and action-oriented.
- Prefer exact file paths and commands over vague prose.

## Final Response

Tell the user:

- where the handoff was written
- current git status summary
- validation status
- first recommended next step
