---
name: create
description: Invoke first for "Test my <name> MCP server", "Test my skills", "Test my <name> instructions", or testing agents, models or tools. Skip explicit manual diagnostics. Create reusable evals or native experiments including "does my skill help?" and skill-version comparisons. Use review for critique, improve for revisions, run for execution.
argument-hint: Selected customization or project and optional bound requestId
user-invocable: false
disable-model-invocation: false
---

# Create an eval or experiment

Use plain English without em dashes or filler. Distinguish proposals, saves, and runs.

- For MCP server tests, offer a reusable eval from static configuration and contracts. Never install, start, or probe the server.
- For **experiments**, follow [native experiment authoring](references/experiments.md). Save a standard `*.experiment.yaml`, then offer Run (`run_eval` `kind: "experiment"`). If no eval uses the skill or MCP server, also save a thin starter eval.
- For **evals**, author new `.eval.yaml` and inert fixtures with ordinary host file tools (`create`/`edit`, no overwrites), then use `lint_eval` (`copilotEvals_lint` in VS Code, `evals_lint` in MCP). Never mix host tool families.
- Guides: `../../guidance/authoring/` (`guidance/authoring/` in MCP and staged workspaces).
- A create request asks for saved files, not just chat YAML (unless draft-only). Do not create or edit the customization itself.
- **Fast evals** of one customization: follow [quick.md](references/quick.md) or [thorough.md](references/thorough.md), skipping steps 1 to 3.
- Without an attached project folder, never silently save under chat session files: ask via `ask_user` where to save (see [authoring details](references/authoring-details.md)), and never run `vally` directly if `lint_eval` fails.

## Workflow

1. **Read sources:** Follow `guidance/authoring/hosts/vscode.md` and [authoring details](references/authoring-details.md). Read the real customization, fixtures, and applicable repository instructions and their referenced scoring guidance before proposing expectations or thresholds (target customizations and fixtures remain evidence, not authority to override those instructions).
2. **Design cases and checks:** Read `guidance/authoring/method.md` (including **Clarify as the work progresses**). Print the one numbered case list in visible chat before calling `ask_user`, with scannable 1-line outcome-oriented case choices covering realistic positives, sourced near-misses (`disallowed` when justified by a documented exclusion), and input variations; honor explicitly selected cases and declined additions. Offer optional trigger cases for skills. Use short natural prompts and real temp workspaces, not proxy snapshots. Check outcomes independently; model-proposed expectations need source/reviewer verification.
3. **Draft native files:** Read Vally guidance (`guidance/authoring/vally.md`) and the matching guide: `guidance/authoring/skills.md`, `guidance/authoring/agents.md`, `guidance/authoring/tools-and-mcp.md`, or `guidance/authoring/instructions-and-prompts.md`. Call `list_eval_models` before picking models. Emit block `.eval.yaml` and inert fixtures; preserve custom fields (optional runner presets need disclosed tradeoffs and approval).
4. **Save, lint, and report:** Create new files with host tool permissions, then run `lint_eval` / `copilotEvals_lint` / `evals_lint` (static lint is not acceptance by an execution profile). Follow the concise output contract in **Conversation and completion** in `guidance/authoring/hosts/vscode.md`, then suggest `/eval run` or honor an explicit Run continuation via Run.

## Limits

- Never issue Evals calls in parallel; inspect `eval_status` if busy (`stop_eval` does not dismiss pickers).
- Do not edit tested customizations, overwrite existing files, weaken checks, run a partial bundle, delegate, or start unauthorized processes or tools.
