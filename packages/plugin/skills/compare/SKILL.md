---
name: compare
description: Invoke this skill first (before calling comparison tools directly) when asked to compare two saved eval runs, test one task with and without a project skill, or compare a committed Git baseline skill version against working-tree edits. Saved-run comparisons are read-only; each skill-comparison arm follows the selected run-approval choice.
argument-hint: Saved run IDs, a project skill to test with and without, or a Git ref for skill versions
user-invocable: false
disable-model-invocation: false
---

# Compare evaluations and skills

Use plain English without em dashes or filler. Report saved, proposed, and executed work separately. Loading this skill grants no permission to prepare, save, or run anything.

- CLI and GitHub Copilot App: use `compare_evals` or `compare_saved_results`.
- VS Code: use `copilotEvals_compare` (`#compareEvals`) to open Compare in Evals Canvas.
- MCP: use `evals_compare_saved_runs` for read-only saved runs.

## Workflow

1. **Match the comparison mode:**
   - **Two saved runs (`intent: "saved"`):** Compare saved runs with `compare_evals` or `compare_saved_results`. Reading saved runs never executes, regrades, or edits files.
   - **With and without a project skill (`intent: "skill"`):** Preview compatible scenarios, closure hashes, and `configurations:` YAML with `previewOnly: true` first, then run isolated baseline and candidate arms.
   - **Working-tree skill versions (`intent: "skill-versions"`):** Compare a committed Git baseline (`baselineRef`, default `HEAD`) against working-tree edits without stashing or reverting.
2. **Follow host and arm boundaries:** Read [compare workflows](references/workflows.md) for MCP handles, VS Code handoff, `protectedCheckIds`, missing-baseline handling, partial arms, and post-Review handoffs.
3. **Explain the result honestly:** Lead with workflow mode, exact `runId` values, arm statuses, pass/fail counts, `trialsPerCase`, `protectedRegressions`, and per-case differences. Preserve Git baseline commits, skill closure hashes, and missing telemetry (`unknown` is never zero or a match).

## Limits

- Do require a separate fresh Allow once decision for each skill-comparison arm unless an applicable Session or Always approval already covers both.
- Do stop with **not run** when no compatible saved scenario exists, and offer Create or Improve.
- Do not invent an `axisKey`, silently downgrade `strict` to `descriptive`, fabricate results, or auto-retry declined approvals.
- Do not claim statistical significance, causal proof, or global effectiveness, or prove ambient host instructions were absent.
- Do not edit project customizations or start another run just from reviewing a comparison.
