---
name: run
description: Run a saved eval or test graders through built-in, MCP, or CLI tools using the selected run-approval choice. Use to run evals, rerun, or test graders. Reports actual result files and outcomes. Use create, review, or improve for other tasks.
argument-hint: Identify the existing eval to select in the host
user-invocable: false
disable-model-invocation: false
---

# Run an existing eval

Use plain English without em dashes, filler, vague claims, or unnecessary jargon. Report proposed, saved, and executed work separately. Executing an eval can invoke models, run tools, and consume AI credits. Calling this skill is not execution approval.

- CLI and GitHub Copilot App: prefer `run_eval` for `copilotEvals_runEval`, `test_eval_checks` for grader tests, and `eval_status`, `stop_eval`, and `configure_eval_runner`; use `eval_status({ watch: true })` instead of polling.
- VS Code: use `copilotEvals_runEval` (`#runEval`), passing the user's eval name as `target` or `{}` for project-scoped selection; for grader tests, use `copilotEvals.testGraders` or Canvas **Test graders**.
- MCP: use `evals_inventory`, `evals_run`, `evals_grader_catalog`, `evals_test_graders`, `evals_status`, `evals_cancel`, and `evals_read_saved_run`.
- Without a host run tool: follow [installed CLI and host run details](references/installed-cli.md).

## Workflow

1. **Confirm execution intent:** Confirm the user asked to run a saved eval unchanged, or test graders without running the subject agent under the shared run-approval setting (`ask_user` if ambiguous). If no saved eval exists for the target skills, invoke `create` to propose one. Keep authoring out of Run.
2. **Prepare and present the run summary:** Lead with the host's **run summary** (eval count, host's prepared case/trial bounds, known vs unresolved models, uncapped spend, and no OS/network sandbox), keeping exact commands and technical disclosure in Details. Read [installed CLI and host run details](references/installed-cli.md) for runner setup, historical cost caveats, MCP runs, and the installed-CLI flow.
3. **Respect the user's approval choice and cancellation:** Every prompt offers **Allow once**, **Allow for this session**, and **Always allow**. Allow once applies to that run only. Session skips prompts process-wide until reset or restart; Always skips until reset. Never reprompt just because workspace, runner, account, trust, tools, content, or size changed. Trust and integrity checks can still fail an invalid run without changing the saved choice. Cancellation is normal; never answer approvals for the user, retry automatically, switch models/credentials, or install runtimes.
4. **Report actual outcomes:** Report status, exact `runId`, and counts/evidence. Zero exit does not mean passing; partial telemetry, grader errors, and cancelled runs remain incomplete. For model errors, follow [reporting guidance](references/installed-cli.md#model-availability-errors). Use Review when asked to explain results.

## Limits

- Do await Evals calls sequentially (never issue Evals calls in parallel except exposed status and owned cancellation); `stop_eval` cancels owned runs/preparation, not a Review picker.
- Do refuse required unsupported hard spend, tool-access, or isolation constraints (total spend and internal model requests are not hard-capped; the disposable workspace is not an OS/network sandbox).
- Do not bypass a bound, denied, partial, or cleanup-uncertain host run with another executor, execute an incomplete partially saved authoring bundle, or treat `vally oracle`, `grade`, or setup scripts as running the eval.
