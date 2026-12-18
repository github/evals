# Native experiment authoring

Use this reference for "does my skill help?", "compare these models",
"compare my skill before and after", "which combination works best?" and
`/eval create experiment`. Save one standard Vally `*.experiment.yaml`, not a
multi-configuration eval, custom contrast, or two separately approved runs.

## Choose the controlled change

Read the selected evals, customization sources, applicable policy and project
configuration first. Reuse a shared set of saved task evals for every variant.
If none measures the requested outcome, draft a thin starter eval together with
the experiment (see [Start from a skill with no evals](#start-from-a-skill-with-no-evals));
never substitute unrelated checks or send the user away to build an eval first.
Prompts must describe the task neutrally, not tell the model to invoke the
selected skill. Do not edit the customization, task, fixtures or graders to
favor a variant.

The baseline is the starting point: the variant every other variant is
compared against. Say it that way to users.

| User question | Native variants and permitted differences |
| --- | --- |
| Does my skill help? | Without / with the selected skill; `vary: ["/environment/skills"]`. Preserve every other configured skill in both explicit skill lists. |
| Did my skill changes help? | Saved Git version / working copy (or another saved version); vary only `/environment/skills`, replacing only the selected skill path. |
| Which model works best? | Baseline model / alternatives via variant `overrides.model`; `vary: ["/defaults/model"]`. Add `/defaults/reasoning_effort` only when intentionally varying supported reasoning effort. |
| Does this MCP server help? | Remove only the selected inherited server with `environment.mcpServers.<name>: null`, retain it in the candidate; vary its escaped JSON Pointer `/environment/mcpServers/<name>`. Never save secrets or credentials from server configuration. |
| Which combination works best? | None, each item alone, and every mix of the chosen skills and MCP servers; starting point `none`. See [Several skills or MCP servers](#several-skills-or-mcp-servers). |
| Does adding X help on top of Y? | Two variants: Y alone (starting point) and Y plus X. |
| What if I change several settings? | Every mix of chosen models, reasoning efforts and skills or servers turned off and on. See [Change several settings](#change-several-settings). |

`overrides` is the YAML field, but model drift guards use `/defaults/model`,
not `/overrides/model`. Preserve other models, settings and environment entries.
Variant skill lists replace inherited lists; an empty list removes all skills.
An empty MCP map does not delete inherited entries; use `null` on the selected
entry, not `environment: null`.

## Save native YAML

- Default to `experiments/<name>.experiment.yaml`, with `../evals/...` references.
  Honor an explicit destination. Eval globs and variant skill/file/git/MCP cwd
  paths resolve from the experiment folder, not the project root.
- Use `name`, one shared `evals` list, `vary`, `baseline` naming a variant key,
  and named `variants` using native `overrides` and/or `environment`. Keep
  variant names unique after case-folding and folder sanitization; use short
  `[a-z0-9._-]` names.
- Retain configured repeats; shared repeats belong in top-level `overrides.runs`
  and workers in `execution.workers`. Explain variant/eval/case/trial fan-out,
  not a promised sample-size guarantee or winner.
- For requested matrices, use native `matrix` axes with JSON Pointer `path` and
  typed `values`, plus a baseline axis-value map. Native matrices have 2 to 256
  cells; use named variants for ragged combinations. Target one MCP/env entry,
  not the whole map. Do not generate a custom expansion or drift checker.
- Only `${eval.name}`, `${eval.path}`, `${eval.dir}`, `${eval.basename}`,
  `${eval.parent}` and `${eval.grandparent}` interpolate experiment variants.
  No Git-ref, environment or custom placeholders exist; `--param` substitutes
  eval inputs, not experiment variables.

Example saved at `experiments/skill-benefit.experiment.yaml` for a project
whose only configured skill is `.agents/skills/triage`:

```yaml
name: Does triage help?
evals:
  - ../evals/triage.eval.yaml
vary:
  - /environment/skills
baseline: without-skill
variants:
  without-skill:
    environment:
      skills: []
  with-skill:
    environment:
      skills:
        - ../.agents/skills/triage
```

Save with ordinary host create/edit tools, no save tool and no extra Evals
approval. New files never overwrite existing files. Read back saved files.
Native checks are advisory, never a save gate: use an exposed experiment check
only when its schema supports experiments; eval-only `lint_eval` is not an
experiment validator. Without it, report **saved, not native-validated**.
Vally owns schema resolution and drift checks; never implement equivalents or
invoke `experiment run --dry-run` as a read-only check.

## Start from a skill with no evals

People often arrive with only a skill (or MCP server) and no eval that uses
it. Do not send them off to build an eval first. Draft both files in one pass:

1. **A thin starter eval**, such as `evals/triage.eval.yaml`: 2 to 5
   realistic tasks drawn from the skill's own description and examples,
   written the way a user would ask and never naming the skill. Give every
   task the same plain-English pass rule in `rubric`, judged by one `prompt`
   grader. Load the skill in `agent_environment.skills` (paths resolve from
   the eval's folder), or the server in `agent_environment.mcpServers`.
2. **The experiment** that points at it, such as the with/without example
   above, where the starting point turns the skill off.

Never make `skill-invocation`, or any check that the skill or server was
used, the pass rule: the "without" variant can never pass it, so the
comparison shows nothing. Judge the outcome the user cares about.

```yaml
name: triage
defaults:
  executor: copilot-sdk
  runs: 1
  timeout: 60s
agent_environment:
  skills:
    - ../.agents/skills/triage
stimuli:
  - name: Task 1
    prompt: Three bug reports came in overnight. Which should we fix first, and why?
    rubric:
      - Ranks urgency by user impact and explains the reasoning plainly.
    graders:
      - type: prompt
        name: criteria-check
        config:
          evidence: [trajectory]
  - name: Task 2
    prompt: A customer says checkout fails only on mobile. How urgent is this?
    rubric:
      - Ranks urgency by user impact and explains the reasoning plainly.
    graders:
      - type: prompt
        name: criteria-check-2
        config:
          evidence: [trajectory]
```

Show the numbered tasks and the pass rule in chat and apply requested edits.
Then save both as new files with ordinary create tools, lint the eval with
`lint_eval`, report both paths, and offer to run the experiment.

## Several skills or MCP servers

Variant skill lists replace the eval's list, so each variant lists every skill
it should have, including other configured skills kept on everywhere. MCP
servers merge by name: `null` turns one off and leaves the others alone.
Name variants by what is on, joined with `-and-`.

- **Which combination works best?** `none` (the starting point), each item
  alone, then every mix up to all together. Every item added doubles the
  variants (2 items make 4, 3 make 8); say so before going past 3 and allow
  at most 6.
- **Does adding X help on top of Y?** Only two variants: Y alone (the starting
  point) and Y plus X.

Which combination of `greet` and `refund` works best:

```yaml
name: Greet and refund together
evals:
  - ../evals/support.eval.yaml
vary:
  - /environment/skills
baseline: none
variants:
  none:
    environment:
      skills: []
  greet:
    environment:
      skills:
        - ../.agents/skills/greet
  refund:
    environment:
      skills:
        - ../.agents/skills/refund
  greet-and-refund:
    environment:
      skills:
        - ../.agents/skills/greet
        - ../.agents/skills/refund
```

Does adding `refund` help on top of `greet`:

```yaml
name: Refund on top of greet
evals:
  - ../evals/support.eval.yaml
vary:
  - /environment/skills
baseline: greet
variants:
  greet:
    environment:
      skills:
        - ../.agents/skills/greet
  greet-and-refund:
    environment:
      skills:
        - ../.agents/skills/greet
        - ../.agents/skills/refund
```

## Change several settings

Users describe changes in plain words: a model, a reasoning effort, a skill
or an MCP server. Never ask them for JSON Pointers or `vary` paths; write
those yourself (`/defaults/model`, `/defaults/reasoning_effort`,
`/environment/skills`, `/environment/mcpServers/<name>`). Each variant is one
mix of the chosen values, and each setting multiplies the count (2 models with
a server off and on make 4). Keep it to 256 or fewer and suggest fewer.

Before choosing subject, variant, or judge models, call `list_eval_models` when
available instead of guessing model IDs.
Reasoning effort must be a value the chosen model supports. Check the host's
model list for each model instead of guessing, and leave reasoning effort out
for a model that does not support it.

Two models, each with and without the `docs` MCP server:

```yaml
name: Models with and without docs
evals:
  - ../evals/support.eval.yaml
vary:
  - /defaults/model
  - /environment/mcpServers/docs
baseline: gpt-5-without-docs
variants:
  gpt-5-without-docs:
    overrides:
      model: gpt-5
    environment:
      mcpServers:
        docs: null
  gpt-5-with-docs:
    overrides:
      model: gpt-5
    environment:
      mcpServers:
        docs:
          type: http
          url: https://example.com/mcp
  claude-sonnet-4.6-without-docs:
    overrides:
      model: claude-sonnet-4.6
    environment:
      mcpServers:
        docs: null
  claude-sonnet-4.6-with-docs:
    overrides:
      model: claude-sonnet-4.6
    environment:
      mcpServers:
        docs:
          type: http
          url: https://example.com/mcp
```

## Skill versions

Use `.copilot/evals/skill-versions/<skill>/<commit>/`, where `<skill>`
mirrors the project-relative skill folder path and `<commit>` is the full
commit SHA the chosen local branch, tag or commit names when the experiment is
created. For example, the `release/1.4` version of `.agents/skills/triage` is
referenced from `experiments/` as
`../.copilot/evals/skill-versions/.agents/skills/triage/<sha>/`; the
working-copy variant uses `../.agents/skills/triage`. Keep the ref name as the
variant name. Use an explicitly selected local ref, defaulting to `HEAD` only
when none was specified. Do not fetch, stash, checkout, revert, or alter the
working skill. To compare a newer commit, create the experiment again.

The shared Runtime copies each commit once into the Git-ignored folder and
reuses it unchanged, binding that commit into approval details. It owns the
one-time `skill-versions/.gitignore` containing `*`. Do not stage copies,
implement a Git loader, or save a sidecar/comment encoding the ref yourself.
`environment.git` materializes the task workspace, not a skill version.
Missing refs/skills block the run; never fall back to the working copy. Plain
`vally` needs those version folders prepared first; a saved path alone does
not make them exist.

## Run and read results

Saving never starts execution. Offer to run the saved experiment; if the request
already includes Run, continue via the Run skill without asking again.
On CLI/App use `run_eval({ target: "experiments/skill-benefit.experiment.yaml",
kind: "experiment" })` when its exposed schema has `kind`; otherwise report
**saved, not run**. One experiment is one shared Activity job and one run
decision covering every variant, using **Allow once**, **Allow for this session**
or **Always allow**. Runtime owns preparation, source/trust/runner rechecks,
cancellation and interrupted-on-restart behavior. Never call legacy
`compare_evals` skill arms or loop over variants with separate `run_eval` calls.

Optional native `--compare` judging consumes additional model tokens/credits;
enable it only when requested and supported by the exposed schema, and include
it in the same run disclosure. Do not invent a `compare` tool argument.
Use returned native report/variant results and Review to explain outcomes.
Exit 0 is not a grading pass. Preserve errors, cancelled variants, partial
results, resolved commits and unknown usage; a small trial count does not prove
statistical superiority.

VS Code/Visual Studio use their exposed experiment-capable run action or Canvas
through the same Runtime. Standalone MCP experiment execution is a follow-up:
do not pass experiment paths to eval-only tools. Missing capability means
**saved, not run**, not two eval runs, a shell fallback, or a different journey.
