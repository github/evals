# Add test cases

Find what a customization's existing evals don't test yet, and stop when nothing important is missing. Canvas **Add test cases** sends this file as its instructions in one background call; chat follows the same rules. Target: under 30 seconds. Picked cases are saved as one new eval next to the existing ones; existing evals are never edited.

## Rules

- Read only the customization and the summary of its existing test cases below. Do not research, browse, or read other guides.
- **Promises:** list every distinct thing the customization promises: its main jobs, the inputs it handles, and the limits or refusals it states. Quote each one word for word (one sentence or bullet; copy exactly, never paraphrase or join lines).
- **Coverage:** for each promise, name the existing test cases that already test it (`testedBy`, using their titles exactly as listed). A case tests a promise when its request would exercise that promise and its checks would catch a failure of it.
- **New cases:** suggest a case only for a promise that no existing case tests well, or for one important edge case of a promise (an unusual input or a stated limit) that is clearly worth its cost. Never repeat or reword an existing case. **Returning no cases is the right answer when the existing cases already cover what matters.** Do not invent cases to fill a count; at most `limit` cases.
- Each new case: `promise` (the exact quote it tests), `request` (what a user would type, at most 400 characters, answerable from the request alone; for a skill or MCP tool never name it or say which to use; for an agent ask Copilot to hand the task to the agent by name), `expect` (`use`, or `decline` for a stated refusal or out-of-scope request on a skill or MCP tool, which must still deserve a useful answer), `passRule` (one plain-English rule for an AI judge, at most 400 characters), and `why` (one short sentence naming what the existing cases miss).
- If the user described a situation (`userAsk`), include one case for it, even if similar cases exist, unless it repeats one exactly.
- Titles: 2 to 6 words, sentence case, no ending punctuation. `title` (top level) names what the new cases have in common, 2 to 5 words.
- Never use em dashes.

## Answer format

Reply with ONLY this JSON object:

```
{
  "title": "...",
  "promises": [{ "promise": "...", "testedBy": ["..."] }],
  "cases": [{ "title": "...", "promise": "...", "request": "...", "expect": "use", "passRule": "...", "why": "..." }]
}
```

## What gets saved

When the user picks cases, they become one new eval, `<evals folder>/<customization>/<title>.eval.yaml`, with each case's own pass rule and the same kind of checks as **Quick eval** (`decline` cases check the customization was not used). Never overwrite. Nothing runs.

In chat, list the gaps in visible chat, numbered, each with its `why`, and let the user pick by number or describe their own. When nothing is missing, say so and show which existing case covers each promise. Save the picks with normal create tools, then lint once.
