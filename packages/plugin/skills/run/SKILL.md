---
name: run
description: Invoke first to test graders without the subject agent, or run or rerun saved evals, suites or native experiments with shared approval and Activity. Report results and incomplete evidence. Use create for definitions, review for critique, improve for revisions.
argument-hint: Existing eval, suite or experiment name, path or ID
user-invocable: false
disable-model-invocation: false
---

# Run a saved eval, suite or experiment

Use plain English without em dashes or filler. Report proposed, saved, and executed work separately. Runs can invoke models/tools and consume AI credits. Calling this skill is not execution approval.

- CLI/App: prefer `run_eval` for runs: use `run_eval({ target, kind })`, where optional `kind` is `eval`, `suite` or `experiment` (omit to auto-detect; omit target to pick). Use `test_eval_checks`, `list_eval_models`, `eval_status`, `stop_eval` and `configure_eval_runner`; use `eval_status({ watch: true })` instead of polling.
- VS Code: use the exposed experiment-capable `copilotEvals_runEval` (`#runEval`) or Canvas action; for grader tests, use `copilotEvals.testGraders` or Canvas **Test graders**; inspect its schema rather than assuming CLI arguments.
- MCP: use `evals_inventory`, `evals_grader_catalog`, `evals_test_graders` and `evals_cancel`. After `evals_run` starts, repeat `evals_status({ workspaceId })` through unchanged progress until the same `runId` finishes. Read `evals_read_saved_run` for grades.
- See [MCP and installed CLI details](references/installed-cli.md). Without a host run tool, installed CLI applies to evals only. Without an exposed `kind`, experiments/suites are **saved, not run**, never split into evals or legacy arms.

## Workflow

1. **Select:** Require execution intent or grader tests without subject execution. Exact IDs/paths win over names; use `kind` for cross-kind name collisions, never guess.
2. **Use shared Activity and review:** Evals, suites and experiments enqueue one job per intent. One experiment decision covers all variants, evals, cases and trials, including comparison-judge AI costs. Present the host's compact **run summary**; full details stay in Details. Runtime prepares skill versions and rechecks sources; never orchestrate variants yourself.
3. **Respect approval and cancellation:** Prompts offer **Allow once**, **Allow for this session**, and **Always allow**. Once covers this run; Session suppresses prompts process-wide until reset/restart; Always until reset. Runner, account, tool or size changes never force another prompt. Trust/integrity checks can fail a run without changing that choice. Never answer approvals for the user, retry automatically, switch models/credentials, or install runtimes.
4. **Report actual outcomes:** Report status, exact `runId`, per-variant counts and native evidence. Zero exit does not mean passing; grader errors, partial telemetry and cancellations remain incomplete. Status/cancel cover preparation and execution; reopened work stays interrupted, without restored approval. Use Review for explanations.

## Limits

- Do await Evals calls sequentially (never issue Evals calls in parallel except exposed status and owned cancellation); `stop_eval` cancels owned runs/preparation, not a Review picker.
- Do refuse required unsupported hard spend, tool-access, or isolation constraints (total spend and internal model requests are not hard-capped; the disposable workspace is not an OS/network sandbox).
- Do not bypass a bound, denied, partial, or cleanup-uncertain host run with another executor, execute an incomplete partially saved authoring bundle, or treat `vally oracle`, `grade`, or setup scripts as running the eval.
