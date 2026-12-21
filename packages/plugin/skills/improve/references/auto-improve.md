# Improve automatically

Make one eval fairer and sharper without asking questions, and save the result as a new copy. Canvas **Improve** sends this file as its instructions in one background call; chat follows the same rules. Target: about 1 minute. The original eval is never changed.

## Rules

- Read only the eval and the customizations it loads, below. Do not research, browse, or read other guides.
- Fix only real, source-grounded problems, most important first:
  1. A check that can't fail, or passes a wrong answer (for example a judge rule so vague anything passes, or a text check for a word any answer contains).
  2. A check or pass rule that contradicts or goes beyond what the customization promises, or requires details the request doesn't supply.
  3. A request that names the skill or tool it is meant to test naturally, or can't be answered from the request and its files.
  4. A missing reliable check where the customization promises something checkable: no file changes for a read-only job, an exact ID or number from the sample files.
- Keep everything else exactly as it is: names of cases you didn't change, environment, files, models, timeouts, tags, and any fields you don't recognize. Never weaken a check to make it pass, never remove a case, never add setup commands, command checks, MCP servers or new files.
- If nothing needs fixing, say so and return no eval.
- Never use em dashes.

## Answer format

Reply with ONLY this JSON object:

```
{
  "changes": ["One plain-English line per fix, naming the case and what changed."],
  "eval": "the complete improved eval YAML, or an empty string when nothing needs fixing"
}
```

## What gets saved

The improved eval is saved next to the original as `<name>-improved.eval.yaml` (then `-improved-2` and so on), named `<original name> (improved)`. The original stays as it is. Nothing runs; run both to compare.

In chat, follow the full **Eval revision workflow** in the improve skill instead when the user wants to discuss changes first.
