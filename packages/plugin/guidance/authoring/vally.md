# Native Vally guidance: authoring and separate execution profiles

Vally CLI/core/server compatibility requires >=0.22.0 without an upper bound, including qualifying prereleases. Never install, silently switch runtimes, or assume unreleased features.

Authoring requires native static lint and safe context capture, not compatibility with an execution profile. This reference is guidance, not an independently enforced schema or validator. Preserve requested coverage and existing custom fields; execution profiles apply at run time only. Direct host-file creation may save without native validation and must not claim lint acceptance or runtime readiness.

Vally 0.21+ declares experiment plugins in `.vally.yaml`, and native static lint may load configured plugins against the original eval/config (without running trials, graders, models, MCP servers, or setup commands; project code must be trusted). In `vally-full-engine-v1`, pre-approval static lint defers until approval. Preserve project config and sidecars in place; never copy or strip plugins to pass lint.

For the stock execution recipe, emit one standalone `.eval.yaml` per file (`name`, optional `type: capability | regression` (note `type: regression` without `defaults.baseline` emits `warning [regression-without-baseline]` and fails `vally lint --strict`, so omit `type` or use `capability` with `tags`/suites when strict lint is enforced without a baseline), `defaults` with `defaults.executor: copilot-sdk`, `agent_environment` when needed, and named single-prompt `stimuli` with native `graders` and optional `tags` such as `difficulty: easy | medium | hard`; never emit a `suites` wrapper, and never use unsupported `mock-executor`; `mock` is a synthetic echo control only). Never add top-level `metadata:` in `*.eval.yaml` (`metadata:` is valid only in `.vally.yaml` at top level or under `suites.<name>.metadata`); use top-level `description`, `version`, `type`, or `tags` (a YAML `key: value` mapping, never a list) for eval labels, and rely on the selected runner schema and native `lint` for accepted `*.eval.yaml` top-level fields. Preserve user-specified executors, graders, timeouts, trials, and supported fields unless tradeoffs are approved. When real usage needs local CLI tools (`git`, `npm`, builds, tests), multi-turn confirmation, or free-form conversational grading, author native full-engine features directly (`agent_environment.commands`, `agent_environment.git`, `turns`, `diff-empty`, `diff-contains`, `run-command`, `prompt` rubric judges) instead of forcing the eval into the bounded single-prompt shape.

At run time only, the bounded profile permits up to 10 cases, 10 graders/case, 1 trial/case, and 60s/1m or 120s/2m deadlines (60s/1m for `mock`); subject-MCP evals permit one case in the whole run with one fresh server. Retain an explicit model or leave selection to approved execution (`auto` is not executable by the bounded profile). These are not generation or save limits.

## Full-engine mode

Author and preserve repeated trials, longer deadlines (set `defaults.timeout` or `stimuli[].constraints.max_duration`, never `stimuli[].timeout`), prompt/panel judges, setup commands (`agent_environment.commands`), HTTPS Git clones, local Git worktrees (`agent_environment.git`), parameter matrices, grader-only files, attachments, multi-turn prompts (`turns`, a YAML list of plain prompt strings, never `{ prompt: ... }` objects), diff/command graders (`diff-empty`, `diff-contains`, `run-command`), and tool simulation (`stimuli[].simulation`); Runtime plans `vally-full-engine-v1` rather than weakening the eval (see [method.md](method.md) for when to use disposable workspaces versus simulation).

Use `stimuli[].simulation` (`tool_overrides`, `max_iterations`) and `vally simulate record` for deterministic tool/MCP responses instead of custom mock wrappers. Matched calls return canned results while non-overridden tools and pattern overrides without a `default` run live; hitting `max_iterations` ends cleanly (`endReason: simulation_cap`).

`vally-full-engine-v1` runs stock Vally with no bounded pre-tool policy under the shared three-choice run approval (**Allow once**, **Allow for this session**, **Always allow**). When prompting, review discloses full-engine effects, setup commands, clone refs, judge/credential exposure (including paid judges on a mock subject), repeated-trial costs, and wall-clock deadline; Session/Always skips re-prompting while workspace trust and integrity rechecks still apply. Setup may be cached across trials, and cancellation cannot undo remote writes or arbitrary setup effects.

`scoring.timeout` is a per-stimulus, per-trial grading budget (full-engine only); grading timeouts retain finished checks and record unfinished ones as errors. Vally 0.22+ uses must-pass grading (`must_pass: true` by default; `must_pass: false` for informational checks). Give every grader a unique slug `name` across the entire file (`vally lint --strict` rejects duplicates across stimuli). Use `config.threshold` on `prompt`/`panel` graders instead of deprecated root `scoring.threshold` or `scoring.weights`.

Full-engine delegates schema/grader/duration limits to Vally (within 998 planned trials, 512,000-byte definitions, and host timer limits) and resolves scalar params, parameter matrices (`!zip`, product arrays, `name_suffix`), and `${KEY=default}` (`$${...}` escapes stay literal), with eval sidecars overriding project defaults.

Custom BYOK model and judge providers are not executable by this profile; parameter matrices (`!zip`, product arrays, and `name_suffix`), local Git worktrees, local project plugins (except `eval_provider`), configured runner executors, remote HTTP/SSE MCP servers, passthrough stdio MCP servers, and up to 32 MCP servers are executable in `vally-full-engine-v1` under the shared three-choice run approval with redacted secret disclosure. Ordinary env vars keep the `EVAL_`/`FIXTURE_`/`TEST_` policy; Windows shell runs require short local paths. Every completed trial and judge outcome/usage is retained separately (missing telemetry stays unknown; strict matched-comparison metadata is not issued for full-engine runs).

| Check | Native configuration | Bounded claim |
|---|---|---|
| `output-contains` | `substring`, optional `case_sensitive`, `negate` | Literal final output, not factual validity. |
| `output-matches` | `pattern`, optional `negate` | Final-output regex; anchor/escape exact requirements. |
| `file-exists` | `path`, optional `negate` | Existence, not behavior. |
| `file-contains` | `path`, `value`, optional `negate` | Text in a bounded relative output file. |
| `file-matches` | `path`, `pattern`, optional `negate` | Regex in that file. |
| `diff-empty` | No config fields | Full-engine check that workspace Git diff is empty (no file edits). |
| `diff-contains` | `value` or `pattern` (exactly one), optional `negate` | Full-engine check on workspace Git diff contents. |
| `run-command` | `command`, optional `args`, `expected_exit_code`, `stdout_contains`, `stdout_matches`, `stderr_contains`, `sub_path`, `timeout` | Full-engine deterministic command/test check in the graded workspace. |
| `completed` | No expected-value field | Completion, not business correctness. |
| `skill-invocation` | Exact `required` / `disallowed` names | Needs source/telemetry qualification. |
| `tool-calls` | `required` / `disallowed` object matchers | Exact name/string args; not success or count. |
| `assistant-contains-tool-output` | Exact `tools` and `pattern` | Echoed result, not proven mutation. |
| `prompt` | Optional `scoring` (`binary` \| `scale_1_5` \| `scale_1_10`), `threshold` (`0`-`1`), `prompt`, `model`, `reasoning_effort`, `evidence`, `evidence_read_budget`; scored criteria go in `stimuli[].rubric` (never `config.rubric`) | Full-engine single-model AI judge; probabilistic judgment, not deterministic proof. |
| `panel` | Required `models` (names or `{model, reasoning_effort}`), optional `scoring`, `threshold`, `aggregation` (`majority` \| `unanimous` \| `mean` \| `median` \| `min`), `criteria` (items with required `name`), `overall_threshold` (with `criteria`), `prompt`, `evidence`, `evidence_read_budget`; criteria go in `stimuli[].rubric` or `config.criteria` (never `config.rubric`) | Full-engine multi-model AI judge panel; probabilistic consensus, not deterministic proof. |

## AI-judge checks

Put scored criteria in `stimuli[].rubric` (a YAML string list on the stimulus), never in `config.rubric` (rejected as an unrecognized field). `config.prompt` only adds extra instructions for the judge; setting `config.prompt` without `stimuli[].rubric` (or `config.criteria` on `panel`) warns `llm-judge-prompt-without-rubric` and scores against the built-in default rubric. Default to `config.scoring: binary` (with `config.threshold: 1` for required checks) or narrow qualitative tiers via `config.scoring: scale_1_5` (with `config.threshold` in `0` to `1` and clear tier anchors in the rubric or prompt) rather than `scale_1_10`, which tends to be noisy. Split broad quality judgments into single-purpose outcome facets using `panel` with `config.criteria` (for independent per-facet `scoring`, `pass_threshold` instead of `threshold`, `required`, and `weight`) or focused items inside `stimuli[].rubric` on a single `prompt` grader (for example, correctness, code quality, completeness, and a short usefulness rubric on hard capability tasks). Instruct judges in `config.prompt` to write brief reasoning before giving a score, and include concrete good and bad examples in the rubric or prompt. For `panel`, set `config.models` and supply criteria via `stimuli[].rubric` or `config.criteria` (each item requires `name`).

```yaml
stimuli:
  - name: summarize-meeting-notes
    prompt: Summarize the meeting notes with action items and owners.
    rubric:
      - Lists every action item with its owner and due date.
      - Omits facts that are not in the meeting notes.
    graders:
      - type: prompt
        name: meeting-notes-quality
        config:
          scoring: binary
          threshold: 1
          prompt: >-
            Explain your reasoning against each rubric item before scoring.
            Good: every listed action item has its exact owner and date from the notes.
            Bad: invents owners or omits an item.
```

## Code-task starter checks

For build/test coding tasks, start with `run-command` graders (full-engine at run time) paired with behavioral assertions and built-in trajectory guardrail graders (full-engine: `loop-outcome` with `max_acceptable_retries`, `max-repeat` and `turn-count` with integer `max`, and `wall-time` with duration `max`) to bound loops, turns, and duration without prescribing rigid tool sequences. In bounded mode, use `negate` rather than negative aliases (`file-not-exists`). Optional `scope` is `parent` or `subagent` (omit for all; never guess `scope: all` or runtime child IDs).

## YAML strings and regexes

Use YAML single-quoted strings (`'...'`) or block scalars (`|` / `>-`) for regex `pattern` values, multi-line `prompt` text, and `agent_environment.commands` entries containing `: ` (such as conventional commit messages like `feat: ...` or `BREAKING CHANGE: ...`) so backslashes (`\b`, `\d`, `\s`) stay intact and YAML does not parse commands as mappings. Keep regexes portable to standard JavaScript `RegExp` (no PCRE-only flags/lookbehinds) and validate every pattern before proposing.

## When authoring tools are unavailable

When no native or MCP lint tool is exposed, state in one plain sentence that native Vally lint is unavailable and proceed directly with the approved host-file creation flow.

## Binding and source paths

Prefer `agent_environment` for new definitions; preserve deprecated `environment` spelling unless approved (supplying both in one block is refused). `skills` lists skill directories (not `SKILL.md`); `files` uses final-eval-relative `src` and workspace-relative `dest`. File staging is not instruction/prompt activation.

`file:`, local-path, and network-share clone references are refused before static lint (along with provider/glob/outside references and complex YAML aliases/tags). Retain unchanged drafts and existing sidecars when authoring context is unsupported rather than dropping fields to pass lint.

## Unsupported essential measurement

Bounded mode excludes multi-turn/attachments, setup/command/custom executors, plugins, simulation, Git environments, `dest_root`, `grading_environment`, remote MCP, root-agent/instruction/prompt selection, and command/program/prompt/panel/diff/transcript/metrics graders. Tool-call matchers do not support sequence, counts, wildcards, or nested/numeric args. Preserve essential requirements as gaps rather than weaker substitutes.

## Evidence and approval

Static lint never runs controls, judges, or models. Run performs its own checks and approval, declaring case/trial/time/zero-retry limits. Total spend and internal model requests are not hard-capped; required unenforceable hard policies must be refused. Disposable workspaces are not OS/network sandboxes, and one attempt does not establish reliability or release policy.
