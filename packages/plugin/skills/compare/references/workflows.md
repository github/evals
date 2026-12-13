# Compare workflows and host details

Use this reference alongside `compare/SKILL.md` when running skill comparisons,
using MCP or VS Code tools, or interpreting partial results.

## MCP saved-run comparison

When no native Compare tool is exposed, use `evals_compare_saved_runs` for
saved results:

1. Refresh unfiltered `evals_inventory`, match exact `runId` values rather than
   titles, and retain their emitted handles.
2. Supply `workspaceId`, `inventoryId`, `originalHandle`, `changedHandle`, and
   an explicitly selected `descriptive` or `strict` mode.
3. If the mode is unclear, ask with a concise 1-2 sentence Markdown `ask_user`
   prompt offering 2-3 defaults (`Strict matched-axis comparison (Recommended)`,
   `Descriptive side-by-side summary`).
4. Use an exact returned `axisKey` for strict reports. Never invent a key,
   silently switch modes, rerun, or publish a receipt. Stop after explaining
   the read-only result.

## Saved runs (`compare_evals` or `compare_saved_results`)

- Pass `original`, `changed`, and `mode` (`"descriptive"` for side-by-side
  outcomes or `"strict"` for matched single-axis comparison) when already
  specified, or omit them to open native pickers.
- Reading saved results never starts a new run, regrades transcripts, or edits
  files.
- Never silently downgrade `strict` to `descriptive` or invent an `axisKey`; if
  strict matching fails, explain why and offer `descriptive`.

## With and without skill (`intent: "skill"`) and skill versions (`intent: "skill-versions"`)

- Call `compare_evals` with `intent: "skill"`, `skill`, and `previewOnly: true`
  first to inspect compatible saved single-eval scenarios, skill closure hashes,
  and reproducible `configurations:` YAML without preparing or running anything.
- For working-tree edits to an existing skill, use `intent: "skill-versions"`
  with `baselineRef` (`HEAD`, `HEAD~1`, `main`, a tag, or a commit SHA;
  defaults to `HEAD`) without stashing or reverting uncommitted edits.
- If no compatible saved single-eval scenario exists (`compatibleEvals` is
  empty or `suggestedAction` is `"create"`), stop with **not run** and offer to
  create and save a focused task eval first using standard file editing and
  Create (or hand off to `improve` for a full baseline -> run -> 1-step edit ->
  compare hillclimb loop). Never invent synthetic results or silently run an
  unrelated eval.
- Each arm uses the current eval and skill files. For skill-version comparisons,
  only the selected historical skill is loaded from Git because it is not
  present in the working tree. Vally owns its usual per-trial workspace.
- Pass `protectedCheckIds` when specific checks must pass in both arms. Omit
  `taskTools` unless you want to restrict Copilot to a specific subset of
  supported workflow tools.
- Each arm follows the user's shared run-approval choice: **Allow once**
  requires a separate fresh decision for Arm 1 (`baseline`) and Arm 2
  (`candidate`), while an applicable **Allow for this session** or **Always
  allow** setting covers both arms. Never bundle one-time approvals or
  auto-retry declined approvals.
- Distinguish picker cancellation (`cancelled: true`), missing Git baseline
  (`status: "missing-baseline"`, **not run**), and partial arm completion
  (`status: "partial"`, keeping the completed arm's `runId` visible while
  reporting the cancelled or failed arm honestly).
- Share the returned reproducible `configurations:` YAML if the user wants to
  commit a multi-configuration `.eval.yaml` experiment.

## VS Code (`copilotEvals_compare`)

Call `{}` to open or focus the **Compare** view in Evals Canvas (with **Saved
runs**, **With and without skill**, and **Skill versions** tabs). If it returns
`opened` or `focused`, guide the user to continue in Canvas and stop; if it
returns `unavailable`, report its message and stop with **not run**.

## Post-review handoff

When handed off from Review after an explicitly approved target-customization fix for
failing trials and a post-fix `/eval run`, compare the saved pre-fix and
post-fix runs (`intent: "saved"`) or evaluate the old vs. updated customization on the
same eval (`intent: "skill-versions"`) before claiming improvement.
