---
name: improve
description: Improve one eval, multiple evals, a requested subset or all project evals, or a native experiment. Save distinct candidates preserving originals. Also guide attended 1-step skill, agent or MCP hillclimbing with measured comparison on CLI, App or VS Code; unsupported on standalone MCP.
argument-hint: Eval, skill, agent, MCP server, requested subset or all project evals
user-invocable: false
disable-model-invocation: false
---

# Improve an eval or customization

Use plain English without em dashes or filler. Report proposed, saved, and executed work separately. An improvement request asks for saved candidate files, not just recommendations.

- CLI, App, and VS Code: write distinct new candidate `.eval.yaml` and fixture files with ordinary host file tools (`create` / `edit`, preserving the original baseline unless in-place editing is explicitly requested) and validate with `lint_eval` (`copilotEvals_lint` in VS Code, `evals_lint` in MCP). Never mix CLI, VS Code, and MCP tool families.
- Shared guides live at `../../guidance/authoring/` from this skill directory (or `guidance/authoring/` in MCP and staged workspaces).
- Improving a skill, agent, or MCP server (or Canvas **Fix with Copilot**): follow [customization hillclimbing and batch scope](references/asset-hillclimb.md). On standalone MCP without file tools, explain that direct customization improvement is unsupported and stop.
- **Add cases** or **auto-improve:** see [add-cases.md](references/add-cases.md), [auto-improve.md](references/auto-improve.md).
- For experiments, follow the experiment revision guidance in that reference instead of the eval workflow.

## Eval revision workflow

1. **Bind the baseline:** Follow `guidance/authoring/hosts/vscode.md` and [customization hillclimbing and batch scope](references/asset-hillclimb.md) for single, subset, or project-wide scope, `{intent: "improve"}` handoffs (`targetAsset.kind` is `eval`), and MCP or direct-save rules. Read the complete baseline and its requirement sources; never invent a hash or run result.
2. **State one hypothesis:** Read `guidance/authoring/method.md` (including **Clarify as the work progresses**). Name the sourced defect or coverage gap and why the candidate is fairer or sharper.
3. **Propose a distinct candidate:** Read the Vally guidance (`guidance/authoring/vally.md`) and only the needed guide: `guidance/authoring/skills.md`, `guidance/authoring/agents.md`, `guidance/authoring/tools-and-mcp.md`, or `guidance/authoring/instructions-and-prompts.md`. Print the one numbered case list in visible chat before asking which cases to save, propose new paths and a distinct eval name/identity, retain the baseline bytes and paths, and preserve custom fields unless changes have disclosed tradeoffs and approval.
4. **Save and lint:** Save the candidate under normal host tool permissions without additional plugin/chat confirmation questions (execution compatibility is not a save requirement) and lint with `lint_eval` / `copilotEvals_lint` / `evals_lint`. Report **candidate proposed** or **candidate saved** and suggest `/eval run` (or honor an explicit Run continuation through the Run skill and the user's selected run-approval choice).

## Limits

- Do await Evals calls sequentially (never issue Evals calls in parallel); inspect `eval_status` for `pendingInput` (`stop_eval` does not dismiss pickers).
- Do keep eval-definition drafting free of customization edits: change only the existing eval definition, never the skill, agent, or tool being tested.
- Do not overwrite baselines, weaken graders, claim unmeasured improvement, or start Create instead of Improve. Run requires a separate explicit request and follows the user's run-approval choice: Allow once, Allow for this session, or Always allow.
