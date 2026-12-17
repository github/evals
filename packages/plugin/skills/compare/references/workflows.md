# Compare workflows and host details

Use this reference alongside `compare/SKILL.md` when running skill comparisons,
using VS Code tools, or interpreting partial results.

Comparing two arbitrary saved runs is not supported on any host. Every
comparison is a native experiment whose scorecard is the result.

## Comparisons use native experiments

Read [native experiment authoring](../../create/references/experiments.md)
before creating with/without-skill, skill-version, model/reasoning-effort, MCP,
combination or matrix comparisons, or a thin starter eval for a skill that has
no evals yet. That is the shared authoring recipe, not an instruction
to call the old skill-comparison executor.

Save the standard `*.experiment.yaml` with ordinary file tools. Do not generate
`configurations:` eval YAML or per-arm run plans.
Use `run_eval({ target: <saved experiment path>, kind: "experiment" })`
on CLI/App through Run when its exposed schema has `kind`; otherwise report
**saved, not run**. The host gives one compact cost/effects summary and one
shared run-approval choice: **Allow once**, **Allow for this session** or **Always allow** decision for
the whole experiment, using the existing approval setting.

Runtime owns Activity, Git skill-version preparation and commit binding,
one-use reservations, cancellation, rechecks and interrupted restart behavior.
A missing Git revision is **not run**; do not replace it with a working copy.
If cancellation or error leaves partial results, retain completed variant
evidence and the exact `runId`; never claim that unrun variants passed.

Read native report and per-variant results via exposed saved-result readers or
authorized file readers. Do not run `vally compare` while merely reading:
comparison judging can consume credits and needs explicit execution intent
and disclosure. Explain grading failures separately from execution/judge errors.

## VS Code (`copilotEvals_compare`)

Call `{}` to open or focus the **Compare** view in Evals Canvas. If it returns
`opened` or `focused`, guide the user to continue in Canvas and stop; if it
returns `unavailable`, report its message and stop with **not run**.

## Post-review handoff

When handed off from Review after an explicitly approved target-customization fix for
failing trials and a post-fix `/eval run`, evaluate the old vs. updated skill on the
same eval in a saved native skill-version experiment (`intent: "skill-versions"`,
baseline `HEAD`) before claiming improvement. Agents and MCP servers have no version
experiment: report the post-fix run result without claiming better or worse.
