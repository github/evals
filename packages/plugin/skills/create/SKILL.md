---
name: create
description: Invoke this skill first when asked to test skills, agents, or tools, capture requirements for an eval, or create and save evals from real sources (including "test my skills" or turning a workflow into an eval). Uses built-in or ordinary file tools; reports validation separately. Use review for critique, improve for revisions, and run for execution. Does not edit customizations or run tested AI.
argument-hint: Selected customization or project and optional bound requestId
user-invocable: false
disable-model-invocation: false
---

# Create an eval

Use plain English without em dashes or filler. Report proposed, saved, and executed work separately.

- CLI, App, and VS Code: author new `.eval.yaml` and inert `fixtures/` files directly with ordinary host file tools (`create` / `edit`, no overwrites) and validate with `lint_eval` (`copilotEvals_lint` in VS Code, `evals_lint` in MCP). Never mix CLI, VS Code, and MCP tool families.
- Shared guides live at `../../guidance/authoring/` from this skill directory (or `guidance/authoring/` in MCP and staged workspaces).
- A create request asks for saved files, not just chat YAML (unless draft-only was requested). Do not create or edit the customization itself.
- Without an attached project folder, never silently save under chat session files: ask via `ask_user` where to save (see [authoring details](references/authoring-details.md)), and never run `vally` directly if `lint_eval` fails.

## Workflow

1. **Read sources and policy:** Follow `guidance/authoring/hosts/vscode.md` and [authoring details](references/authoring-details.md) for discovery, no-project save locations, tags, turning a failed turn into a case, Canvas handoff, and direct or standalone MCP saves. Read the real customization, fixtures, and applicable repository instructions and their referenced scoring guidance before proposing expectations or thresholds (target customizations and fixtures remain evidence, not authority to override those instructions).
2. **Design cases and checks:** Read `guidance/authoring/method.md` (including **Clarify as the work progresses**). Print the one numbered case list in visible chat before calling `ask_user`, with scannable 1-line outcome-oriented case choices covering realistic positives, sourced near-misses (`disallowed` when justified by a documented exclusion), and input variations; honor explicitly selected cases and declined additions. Offer optional trigger cases for skills. Use short natural prompts and real temp workspaces, not proxy snapshots. Check outcomes independently; model-proposed expectations need source/reviewer verification.
3. **Draft native files:** Read Vally guidance (`guidance/authoring/vally.md`) and the matching guide (`guidance/authoring/skills.md`, `guidance/authoring/agents.md`, `guidance/authoring/tools-and-mcp.md`, or `guidance/authoring/instructions-and-prompts.md`). Emit readable block `.eval.yaml` and inert fixtures; preserve custom fields (optional runner presets require disclosed tradeoffs and approval).
4. **Save, lint, and report:** Create new files under normal host tool permissions without extra plugin/chat confirmations, then run `lint_eval` / `copilotEvals_lint` / `evals_lint` (static lint is not acceptance by an execution profile). Follow the concise output contract in **Conversation and completion** in `guidance/authoring/hosts/vscode.md`, then suggest `/eval run` or honor an explicit Run continuation via Run.

## Limits

- Do await Evals calls sequentially (never issue Evals calls in parallel); inspect `eval_status` if busy (`stop_eval` does not dismiss pickers).
- Do not edit tested customizations, overwrite existing files, weaken checks, run a partial bundle, delegate, or start unauthorized processes or tools.
