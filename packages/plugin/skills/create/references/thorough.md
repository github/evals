# Thorough eval

A complete eval for one customization: a case for each thing it promises, with small sample files and reliable checks where they fit. Canvas **Create eval → Thorough eval** sends this file as its instructions in one background call; chat follows the same rules. Target: 1 to 2 minutes. The rules come from `guidance/authoring/method.md`.

## Rules

- Read only the customization below. Do not research, browse, or read other guides.
- **Promises:** list every distinct thing the customization promises: its main jobs, the inputs it handles, the limits or refusals it states, and anything it must not change. Quote each one word for word from the customization (one sentence or bullet; copy exactly, never paraphrase or join lines). Usually 2 to 6.
- **Cases:** one case per promise, at most 6. Each case:
  - `promise`: the exact quote it tests.
  - `request`: what a user would type, at most 400 characters, answerable from the request plus the case's sample files. For a skill or MCP tool, never name it or say which one to use. For an agent, ask Copilot to hand the task to the agent by its exact name.
  - `expect`: `use` when the customization should handle the request, `decline` when the promise says it should not (a stated refusal or out-of-scope job). `decline` cases only for skills and MCP tools, and the request must still deserve a useful answer.
  - `passRule`: one plain-English rule for an AI judge: the observable things a passing answer does that follow from the promise, and the mistakes that fail it (at most 400 characters). Never require details the request and files do not supply.
  - `files` (optional): up to 3 small sample files the request needs, each `{ "path": "relative/path", "content": "..." }`, at most 4,000 characters each, no secrets or real personal data. Prefer files over pasting large inputs into the request.
  - `readOnly` (optional): `true` when the promise says the customization must not change files (for example it only reads, reports, or asks before editing). This adds a reliable "no files changed" check.
  - `mustInclude` (optional): a short exact phrase a correct answer always contains (an ID, a number, a file name from the sample files). Only when it is certain; this adds a reliable text check.
- Prefer reliable checks (`readOnly`, `mustInclude`) over relying only on the judge, but never invent one the promise doesn't support.
- Titles: 2 to 6 words, sentence case, no ending punctuation. `title` (top level) names the eval, 2 to 5 words.
- Never use em dashes.

## Answer format

Reply with ONLY this JSON object:

```
{
  "title": "...",
  "promises": ["..."],
  "cases": [
    { "title": "...", "promise": "...", "request": "...", "expect": "use", "passRule": "...",
      "files": [{ "path": "...", "content": "..." }], "readOnly": false, "mustInclude": "..." }
  ]
}
```

## What gets saved

- `<evals folder>/<customization>/<title>.eval.yaml` with one case per entry, loading the customization. `use` cases check the customization was used; `decline` cases check it was not and that the answer is still useful. Sample files go in `<evals folder>/<customization>/fixtures/<title>/` and are copied into each case's workspace.
- Never overwrite: a taken name gets `-2`, `-3`. Nothing runs.

In chat, write these files with normal create tools in the shapes in `guidance/authoring/skills.md`, `guidance/authoring/agents.md` and `guidance/authoring/tools-and-mcp.md`, then lint once. If lint is blocked (no runner selected), say so in one line; do not investigate.
