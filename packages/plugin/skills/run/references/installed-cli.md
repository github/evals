# Installed CLI, runner configuration, cost caveats, and MCP runs

Use this reference alongside `run/SKILL.md` for runner configuration, run
summary formatting, historical cost rules, MCP runs, and running through an
installed CLI when no host run tool is available.

## Runner configuration

- On CLI or GitHub Copilot App, use `configure_eval_runner` with absolute
  `nodePath` and `evaluatorPath` (and optional `copilotPath` only when the user
  explicitly requests a custom Copilot CLI override). Do not run unrequested
  package-manager installs (`npm`/`pnpm`) or Docker during an eval run.
- In VS Code, ignore workspace-level settings unless the host reports trust.
  When trusted, legacy `copilotEvals.nodePath` and `copilotEvals.evaluatorPath`
  values import once; use shared Evals runner settings before asking the user
  for installation paths. A workspace-level evaluator setting is not
  authorization to probe its path: approve it explicitly in runner setup.
  Auto-discovered declared project dependencies remain supported, while checkout
  or alias paths resolving into the workspace require explicit selection.
- Verification checks executable version and identity only, not installation,
  credentials, saving, or running. Report the verified identity and scope; a
  refused or failed selection never permits runner fallback. Old `.run-lock`
  markers do not block Native Run or standalone Vally and never authorize
  executor fallback.

## Run summary and historical cost

Make the host's **run summary** the primary explanation, not a raw command:
eval count, selected case count, known model IDs/count (explicitly identify
unresolved default models), and total configured eval/model executions. Count
the actual plan entries, not cases or an assumed Cartesian product. Shared
Activity runs cover an eval, suite or experiment in one decision; experiment
summaries include variant/eval/case/trial fan-out and any requested native
comparison-judge AI costs. A mock subject does not make paid judges free.

Example summary (only when the selected plan establishes these values):

> Run 1 eval with 4 cases using model-a (explicitly configured)?
> Total executions: 1 configured eval/model run; 4 planned case trials.
> Uses AI credits; spend is uncapped. Tools are not OS/network sandboxed.
> Details: exact command, inputs, effects, limits, authentication and output paths.

- Put complete technical disclosure below the summary or in an inspectable
  Details option before approval. Opening Details is not approval or permission
  to prepare again.
- Distinguish cases, repeated trials, retries, and internal model requests.
  Always retain known model IDs when other models are unresolved. A mock subject
  does not establish that full-engine judges make no model calls. Say unknown
  with the reason when counts, model identity/access, or cost history cannot be
  established; unknown is not zero.
- Present **historical cost** only from saved, verified actual measurements.
  Identify the current or previous eval version by its source hash, and preserve
  the recorded model, unit, and measurement source. Never combine currencies,
  estimate costs from tokens, or attribute unknown provenance by name. Keep the
  asterisk beside every cost range and this caveat visible:

> * Historical costs don't guarantee the next run's cost. Changes to the eval, the customization being tested or your product can change costs, even with the same eval version.

Unavailable history is a warning, not a run prerequisite. Preserve invalid saved
evidence and show no unverified range.

## Model availability errors

Do not check model availability before a run. If execution reports that a model
is unavailable, use the standard result-details error display to name the model
and explain that the account used to run the eval cannot use it. Include any
account or plan reason the runner provides, and tell the user to update access
or choose a model they can use before running again. Preserve the underlying
error and keep authentication or network failures distinct. Never switch models
or retry automatically.

## MCP runs (`evals_run`)

Standalone MCP experiment/suite execution is a follow-up. Unless the exposed
schema explicitly supports the selected kind, report **not run**; never send an
experiment to an eval-only handle or split it into separately approved evals.

With the compiled MCP host, refresh `evals_inventory`, follow needed pages or
filter by kind `eval`, and choose one exact complete saved eval with its current
provenance, path, and source hash. Call `evals_run` with
`{workspaceId, inventoryId, handle, authentication}` only after the user
requests execution. Its canonical full run review and separate host approval are
still required. A post-save Run prompt is a continuation question, not approval.
No answer or a decline means no execution; stale selections cannot choose a
different eval. The host may accept automatically, so acceptance does not prove
a person approved; never infer authentication or approve an unsupported policy.
After `started`, repeat `evals_status({ workspaceId })` with brief pauses while
the same `runId` is active, even at 0 completed. Give progress updates without
ending the turn. Wait for `completed`, `failed` or `cancelled`. MCP has no
`watch` argument. For a status-only request, give one snapshot.

Read `evals_read_saved_run({ workspaceId, runId })` for that run's grades.
Completed runs can have failed grades. If status loses the ID, changes runs or
times out, check the original saved ID. Without terminal evidence, report the
last known progress and why the outcome is unknown. Never relaunch to check.
`evals_cancel` targets the session's current action, not a specific ID. For a
requested run cancellation, first confirm the active `runId` still matches.
Never cancel if ownership is unclear or changed. `stopping` does not confirm
cleanup; flag `cleanupUncertain` explicitly.

If the exposed schema supports `requestId`, choose a unique ID (1-80 ASCII
letters, digits, or hyphens) before the first call and retain it for any
explicitly requested retry of the same intent. Do not create a fresh ID to work
around denial, changed inputs, pending approval, or cleanup. A response with
`reused: true` reports the existing run (`runStatus` is its observed state, not
a new launch). If `reason` is returned with cancellation, distinguish `denied`
from `cancelled`.

## Installed CLI without a host run tool

The procedure below is for single evals only. It does not replace the shared
Activity and approval journey for suites or experiments. If that host action is
unavailable, report the gap rather than running `vally experiment` in a shell.

Missing MCP/native tools alone must not turn a run request into instructions for
the user to execute. With ordinary terminal tools and an installed compatible
runner, perform the requested run after exact approval:

1. Select one complete saved eval and read its actual definition, sources, and
   declared tools/configuration in the authorized project. Preserve their bytes.
   Resolve an explicitly configured executable or existing project-local runner;
   inspect its version and supported help before choosing arguments. Never use a
   downloading `npx`, install dependencies, infer credentials, or switch runners.
   Resolve the definition's `defaults.runs`, inherited configuration, and user
   requirements before preparing approval. Pass `--runs <defaults.runs>` when
   set (or omit `--runs` so Vally uses `defaults.runs`, defaulting to 1), and
   disclose total planned `cases × runs` trials across resolved eval/model
   configurations with zero automatic retries under one exact host cost/effect
   confirmation before running; never override multi-trial `defaults.runs` to 1.
2. Use the selected runner's actual `eval` command, not `vally oracle`, `grade`,
   setup scripts, or a mock replacement. For the documented compatible CLI, the
   interface is
   `vally eval --eval-spec <file> --workers 1 [--runs <n>] --max-retries 0`.
   Add its supported finite `--timeout` and `--shutdown-timeout`, explicit
   `--work-dir`, and new owned `--workspace`/`--output-dir` paths. Create
   `--workspace` in a private owned temporary directory outside the project so
   staged skills and instructions cannot enter project discovery. Keep raw output
   outside sources and Evals' canonical results store under a discovery-excluded
   path, for example `.cache/eval-cli-runs/<unique-run>/`. Never reuse another
   run's directories. Preserve the eval's executor and the user's model; disclose
   any unknown backend-selected model rather than inventing an identity.
3. Lead with the run summary above, derived from the selected CLI's resolved
   eval/model combinations, not the native host's one-configuration limit. Show
   the exact executable, argument vector, working directory, input identities,
   output paths, model/authentication source, tool/network exposure, and finite
   limits before asking the host confirmation tool for exact execution approval.
   Disclose uncapped spend and ambient discovery; refuse required controls the
   CLI cannot enforce. An existing project launcher is eligible only within this
   same no-host-tool path and only after inspecting its actual selection,
   configuration, and argument forwarding, verifying that it preserves the
   selected model and the configured-runs, one-worker, zero-retry,
   finite-timeout, and owned-output controls above. A rejected global runner
   does not authorize switching to a project launcher.
4. Recheck sources and executable identity after approval. Run once with bounded
   captured output and a finite outer timeout; own and cancel only its process
   tree. Retain failed/cancelled evidence. Never retry to manufacture a pass.
5. Read the actual CLI result artifacts and report their paths, counts, errors,
   and available model/usage evidence. Process exit zero alone is not a passing
   eval. Raw CLI artifacts are not Evals saved-run records; do not synthesize
   canonical receipts or invent an Evals run ID. Never rewrite historical
   records to add them.

If no compatible runner, terminal capability, or required approval is available,
report that specific prerequisite. Do not claim MCP is required or that
execution happened.
