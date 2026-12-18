# CI setup, fallback editing, and starter pins

Use this reference alongside `setup/SKILL.md` for GitHub Actions CI setup,
direct file editing when Setup tools are absent, and updating lagging starter
repository pins.

## Suite and experiment Evals CI (`add_eval_ci`)

After bare `/eval setup` is saved or confirmed unchanged, if `inspect_eval_setup`
returned `ciAvailable: true` (and `add_eval_ci` is available), ask **Set up a
GitHub Actions CI workflow now?** Accepting continues immediately; declining
stops without reading or writing workflows. When `ciAvailable` is `false`, skip
that prompt. `/eval setup ci` and `/eval init ci` request CI directly; `ci` is
never a suite name.

When `ciAvailable: true` and the user wants the Evals Action
template:

1. Inspect the current configuration. Select a configured suite, saved
   `*.experiment.yaml` files, or both. A suite is optional for experiment-only CI.
   Native suites select evals, not experiments; connect experiments in the
   workflow instead of adding invented suite fields.
2. Call `add_eval_ci` with the request ID, optional selected `suite` (or `""`
   for experiment-only CI), `experiments` (an array of explicit project-relative
   paths), and exact saved proposal ID when Setup changed `.vally.yaml` (omit
   proposal ID when `.vally.yaml` is already valid and unchanged). Supply `when`
   (`manual`, `pull-requests`, or `manual-and-pull-requests`), plus optional
   `filename`, `transcriptUploads`, or `dependabotUpdates`, to complete CI
   setup directly without opening interactive host forms (ideal in
   non-interactive CLI sessions).
3. The CI form asks when evals run (manual, pull requests, or both), the
   workflow filename, the optional suite, experiment file paths, and whether
   to upload detailed transcripts. Default to keeping the existing setting, with
   uploads off when absent; users can explicitly choose off or on.
4. Preserve conditional settings without evaluating them and show unresolved
   behavior honestly in exact review. Explain sensitive content and artifact
   access/retention before opt-in; normal structured reports remain enabled.
5. Submitting the settings requests the workflow write under normal host
   permissions; it does not approve execution, and it does not ask for secrets,
   actors, environments, versions, or push branches.

## Direct editing without Setup or CI tools

This transfers configuration references, not credentials or execution approval.

- When the user asks to create, customize, or improve `.github/workflows/*.yml`
  (including when `ciAvailable` is `false`, `add_eval_ci` is unavailable, or the
  requested workflow goes beyond `add_eval_ci`'s suite-and-experiments template with
  marketplace validation, `vally` CLI steps, or multi-job workflows), edit
  `.github/workflows/*.yml` directly with standard host file tools
  (`create`/`edit`) under normal host permissions. When authoring a starter
  Evals CI workflow directly, always include:
  - `github/evals-action@v0` (do not hand-roll raw `npx vally` scripts for standard suite runs),
  - a same-repository fork-PR guard (`if: github.event_name == 'workflow_dispatch' || github.event.pull_request.head.repo.full_name == github.repository`),
  - a `concurrency:` block (`group: evals-${{ github.workflow_ref }}`, `cancel-in-progress: false`) for serialized PR reporting,
  - top-level `permissions: { contents: read }`, job-scoped write permissions (`copilot-requests: write`, `pull-requests: write`), `actions/checkout` with `persist-credentials: false`, and `upload-transcripts: false` unless the user explicitly opts in.
- Without `inspect_eval_setup`, `plan_eval_setup`, and `save_eval_setup` (or for
  fields outside `paths` and `suites`), edit `.vally.yaml` and
  `.github/workflows/*.yml` directly in the authorized workspace with standard
  host file tools (`create`/`edit`, preserving existing fields and comments), or
  use **Canvas Settings -> Project configuration** when unavailable.
- Never bypass a pending or failed `save_eval_setup` with host file or shell
  tools, never invent an Action/plugin commit SHA or secret, and never claim CI
  ran or passed when only workflow files were edited. Do not install anything,
  run evals, publish, or modify eval sources here.

## Update lagging CI and starter pins

When a repository created from a starter marketplace template or an earlier Evals
release lags behind the installed version, inspect `.github/workflows/` (an older
Action commit, a mutable Action ref, or a script-based `jobs.evals` step),
`marketplace.json` or `.github/plugin/marketplace.json` (remote `eval` plugin
`version`, `ref`, and 40-character `sha`), and `.github/dependabot.yml`
(`github-actions` updates):

- When `ciAvailable: true`, run `add_eval_ci` (`/eval setup ci`) to update
  `jobs.evals` to `github/evals-action@v0` while preserving unrelated workflow
  content, existing `jobs.evals.environment` gates (such as starter
  `environment: evals`), and existing manual-only trigger defaults unless
  pull-request triggers are explicitly chosen (when `ciAvailable` is `false`,
  apply requested workflow edits with standard host file tools instead). In
  starter catalog repositories without root `github-actions` maintenance, the CI
  form also offers adding weekly `github-actions` updates in
  `.github/dependabot.yml` while keeping existing ecosystems and comments by
  default.
- The generated `@v0` Action ref is a moving major-version tag: it can advance
  without a workflow edit and is less reproducible than a commit-SHA pin.
  Disclose this tradeoff and suggest pinning a vetted SHA manually when
  immutable provenance is required. Existing repository SHA-pinned workflows are
  not changed unless the user reviews and saves an explicit workflow update.
- Canvas CI Settings offers an explicit local suite-coverage preview through the
  shared resolver. Treat its eval/stimulus selection and declared model defaults
  as local evidence only; it does not run evals or predict the future GitHub
  checkout, runner, or effective model routing.
- CI setup never edits `marketplace.json` or `package.json`. If a remote `eval`
  plugin entry in `marketplace.json` lags or lacks a 40-character commit `sha`,
  guide updating `version`, `ref`, and a verified 40-character commit `sha`
  together (or running the repository's remote-pin update helper and check
  script) under normal host permissions; do not invent an unverified commit SHA.

## CI references

- CI setup configures an optional suite and explicit experiment files in `.github/workflows/` using the built-in
  GitHub Actions token (`copilot-requests: write`) and optional transcript
  uploads when the CI Action integration is available.
- The Action's `experiments` input is a multiline list of project-relative
  experiment files, run with `vally experiment run`. Vally owns variant resolution,
  grading and native results. Failed grades do not necessarily produce a nonzero
  runner exit; use the Action's result reporting and `--require-pass` gating, not
  exit code alone.
- Suite and experiment selections use separate Action steps with distinct
  `report-id`s (`evals` and `experiments`). Never combine `experiments` with
  `suite`, `eval-paths` or `tags` in one Action step. Experiment execution uses
  settings in its YAML; do not pass eval-only `model`, `runs`, `timeout` or
  `max-retries` inputs. `workers` remains supported.
- Git skill-version paths use `.copilot/evals/skill-versions/<skill>/<commit>/`.
  The skill segment mirrors the project-relative source folder, and the last
  segment is the full commit SHA pinned when the experiment was created. The
  Action prepares these ignored folders from Git before each run. Generated
  experiment workflows check out full history; pinned commits must exist in the
  CI checkout. Never commit generated
  folders or replace an unavailable ref with the working copy. Plain `vally`
  requires preparing these folders first; it does not materialize Git skills.
- Sharded workflows are advanced direct edits: choose exactly one experiment,
  set `command: run`, `experiment-shard: i/n` and a shared `report-id` for each
  matrix job. The Action supplies a stable native `--run-id` derived from the
  workflow run, report ID, checked-out commit and each referenced skill
  version's commit, so all shard and merge jobs must check out the same SHA
  with `fetch-depth: 0` or merge fails closed. Shard artifacts carry projected
  results only (no model output, events or grader evidence; eval file paths
  remain so `vally experiment merge` can match results).
  `experiments` is valid with `command: all`, `run` or `merge`, not `lint` or
  `plan`. A dependent
  job uses `command: merge`, the same single experiment and `report-id`, then
  `vally experiment merge --require-pass` supplies the authoritative verdict.
  Merge selects the latest attempt for each shard index in the same workflow
  run, so rerunning failed shard jobs does not discard successful shards.
  Shards are partial, not complete verdicts. Use `command: report` for comments;
  keep shard execution and result-only merge/report permissions separate.
- Advanced CI configuration: use separate jobs and explicit permission
  boundaries for untrusted pull requests and artifact retention.

These references do not authorize saving, credential access, or execution.
