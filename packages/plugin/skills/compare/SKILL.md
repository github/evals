---
name: compare
description: Invoke this skill first (before calling comparison tools directly) when asked to compare skills, models, agents or tools, or to create a native experiment that answers "does my skill help?", "compare these models" or "compare my skill before and after". Saves standard experiment YAML with ordinary file tools, then offers one shared run approval for the whole experiment.
argument-hint: Experiment, skill, models or Git ref to compare
user-invocable: false
disable-model-invocation: false
---

# Compare with a native experiment

Use plain English without em dashes or filler. Report saved, proposed, and executed work separately. Loading this skill grants no permission to run anything.

- CLI and GitHub Copilot App: `compare_evals` returns native experiment YAML for `intent: "skill"` (with vs without) or `intent: "skill-versions"` (Git baseline vs working copy) without saving or running. Save experiments with ordinary file tools and run them with `run_eval` and `kind: "experiment"`.
- VS Code: `copilotEvals_compare` (`#compareEvals`) opens Compare in Evals Canvas. Natural-language authoring can save experiment files directly.
- MCP: there is no comparison tool. Experiment execution requires an exposed experiment-capable tool; never substitute eval-only tools.

## Workflow

1. **Match the intent:**
   - **Does my skill help?** Save a with/without-skill experiment using the same neutral task evals and changing only access to the selected skill.
   - **Compare these models:** Call `list_eval_models` when available before picking subject or judge models instead of guessing; save baseline and alternative model variants while retaining tasks, graders and environment.
   - **Compare my skill before and after:** Save Git-ref and working-copy skill variants without stashing or reverting user edits.
   - **Which combination works best?** Save variants for none, each skill or MCP server alone, and mixes, or Y alone versus Y plus X.
2. **Author and save:** Follow [compare workflows](references/workflows.md) and Create's native experiment reference. Default to `experiments/*.experiment.yaml` with `../evals/...` references. Save with ordinary create/edit tools, no save tool and no extra approval. If no eval uses the skill yet, draft a thin starter eval with the experiment.
3. **Offer Run:** Use the Run skill for the complete saved experiment. Honor an explicit Run continuation; otherwise offer it. One Activity job and one shared run-approval decision cover every variant, not separate arm approvals. Runtime owns preparation, cancellation and source/trust/runner rechecks.
4. **Explain recorded outcomes:** Retain exact `runId`, baseline and variant identities, Git commits, case/trial counts, per-case differences, errors and partial results. Distinguish observed grading from optional native comparison-judge output. Unknown usage is never zero.

## Limits

- Do await Evals calls sequentially; do not loop through variants or run variants as separate evals.
- Comparing two arbitrary saved runs is not supported. To compare, save and run a native experiment, then read its scorecard.
- Do not fabricate results or auto-retry declined approvals.
- Do not claim statistical significance, causal proof, or global effectiveness, or prove ambient host instructions were absent.
- Do not edit project customizations or start another run just from reviewing results. Missing experiment support means **saved, not run**, not a fallback executor.
