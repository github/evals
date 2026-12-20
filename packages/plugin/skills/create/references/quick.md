# Quick eval

The fastest useful eval for one customization: one typical request with its own pass rule, plus trigger checks for a skill or MCP tool that has none. Canvas **Create eval** sends this file as its instructions in one background call; chat follows the same rules. Target: under 30 seconds.

## Rules

- Read only the customization below. Do not research, browse, or read other guides.
- **Promise:** quote, word for word, the one sentence or bullet of the customization that describes its main job. Copy it exactly; do not paraphrase or join lines.
- **Request:** the most typical thing a user would type for that job, at most 400 characters. Answerable from the request alone, with any small sample input inline and no private files, accounts or secrets. For a skill or MCP tool, never name the skill, tool or server and never say which one to use. For an agent, ask Copilot to hand the task to the agent by its exact name (this is a forced hand-off, not natural routing).
- **Pass rule:** one plain-English rule an AI judge applies to the answer: the observable things a passing answer does that follow from the promise, plus the mistakes that fail it (at most 400 characters). Never require details the request does not supply.
- **Trigger checks** (only when asked): 2 natural requests the customization should handle, and 2 close requests that sound similar but are out of its scope, each with its own useful answer. Never name the customization or say "do not use it". Near-misses come from what the customization says it does not do, or from the nearest neighboring job.
- Titles: 2 to 6 words, sentence case, no ending punctuation, saying what the case checks.
- Never use em dashes.

## Answer format

Reply with ONLY this JSON object:

```
{
  "case": { "title": "...", "promise": "...", "request": "...", "passRule": "..." },
  "triggers": {
    "use": [{ "title": "...", "request": "..." }, { "title": "...", "request": "..." }],
    "avoid": [{ "title": "...", "request": "..." }, { "title": "...", "request": "..." }]
  }
}
```

Omit `triggers` unless trigger checks were asked for.

## What gets saved

- `<evals folder>/<customization>/typical-request.eval.yaml`: the case, loading the customization, with a check that it was used (a skill invoked, an MCP tool called, or the task handed to the agent) and an AI judge applying the pass rule. Instructions and prompts can't be loaded by the eval runner yet, so their quick eval checks the answer against the pass rule only and says so.
- `<evals folder>/<customization>/<customization>-triggers.eval.yaml` when trigger checks were asked for: `use` cases require the skill or tool, `avoid` cases forbid it, no answer-quality checks, tagged `check: skill-trigger` (or `check: mcp-tool-trigger`) plus `skill: <folder>`.
- Never overwrite: a taken name gets `-2`, `-3`. Nothing runs.

In chat, write these files with normal create tools in the shapes in `guidance/authoring/skills.md` and `guidance/authoring/tools-and-mcp.md`, then lint once. If lint is blocked (no runner selected), say so in one line; do not investigate.
