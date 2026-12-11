# Native Vally guidance: authoring and separate execution profiles

Vally CLI/core/server compatibility requires >=0.22.0 without an upper bound,
including qualifying prereleases; the lockfile fixes the build/test resolution.
A user's selected compatible runtime is a separate resolved executable/version/profile identity.
Use existing supported discovery/validation; never install, silently switch
or infer features from newer upstream docs.

Authoring requires native static lint and safe context capture, not compatibility
with a runner. `authoringContract` describes preservation and authoring limits;
`backendProfile` is execution-only, including its additional full-engine profile.
Keep source/schema diagnostics, authoring limitations, execution compatibility,
runtime readiness and fresh approval distinct. Static lint is not complete schema
or project-config certification; unknown executors may pass without being loaded.
This reference is guidance, not an independently enforced schema or validator.
Create/Improve's backend-absent host-file procedure may save approved files without
native validation; it must not claim backend acceptance or runtime readiness.

Vally 0.21 moves experiment plugin declarations to `.vally.yaml` and native
lint can load project plugins while checking an eval. An explicit static lint
checks the original eval and its original project configuration; it may load
configured plugin modules, but does not run eval trials, score graders, call a
model, start MCP servers or run setup commands. This is the same native
configuration behavior as invoking Vally directly. The configured runner and
project code must be trusted; this is not an OS sandbox.

`vally-full-engine-v1` supports local project plugins, configured executors and
backend defaults under the shared three-choice run approval (with full-engine
effects and trust review disclosed when prompting), while `eval_provider` plugins
remain unsupported. During full-engine run preparation, pre-approval static
lint is deferred until the user approves the run. Preserve project
configuration, sidecars and references at their original locations; do not
make temporary copies or remove plugin declarations to get a check accepted.
Changes to inspected inputs during lint invalidate the result.

For the stock execution recipe, use a named eval with `defaults.executor: copilot-sdk` for actual behavior and
named single-prompt `stimuli` with native `graders`. `mock` is a synthetic
fixture/echo control, not real customization behavior. `mock-executor` is not supported.
Emit one standalone eval per `.eval.yaml` file, with `name`, `defaults`,
`agent_environment` when needed, and top-level `stimuli`. Do not emit a
`suites` wrapper: this host runs the individual eval definition, not a suite
collection. Existing suites or unfamiliar constructs can still be read/reviewed;
the excerpt reader must not flatten them into a standalone candidate.
Preserve requested coverage and existing custom fields, executors, graders,
timeouts and trials. Do not substitute this recipe for the user's configuration.
Runner presets or material adaptations need disclosed tradeoffs and approval.

At execution only, the source-observed bounded profile permits up to ten cases/ten graders per
case, one trial per case and 60s/1m or 120s/2m task deadlines; mock permits
60s/1m. A subject-MCP definition permits one case in the whole run with one
fresh owned server. That does not restrict an Evals MCP transport to one task.
Do not choose another model for the user; retain an explicitly requested
model or leave selection to approved execution. `auto` is not executable by this profile.
These are not generation or save limits.

## Full-engine mode

When the measurement needs repeated trials, longer native deadlines, prompt or
panel judges, setup commands, HTTPS Git clones, local Git worktrees, parameter
matrices, grader-only files, attachments, multi-turn prompts or tool simulation
(`stimuli[].simulation`), preserve them.
The Runtime can plan `vally-full-engine-v1` instead of weakening the eval to fit
`vally-bounded`. Discovery and authoring report this profile as advisory
compatibility only; Run enforces it. Supported shape is not native validation or
execution readiness.

Use Vally's native `stimuli[].simulation` (`tool_overrides` and `max_iterations`)
and `vally simulate record` for deterministic tool or MCP responses instead of
building custom mock wrappers. Simulation runs in `vally-full-engine-v1`:
matched tool calls return canned responses while non-overridden tools and
pattern overrides without a `default` still run live. Hitting `max_iterations`
stops cleanly (`endReason: simulation_cap`) rather than failing as a run error.

This mode uses the selected stock Vally engine and has **no bounded pre-tool
policy**. It uses the shared three-choice run approval (**Allow once**, **Allow
for this session**, **Always allow**): when prompting, the review discloses
full-engine effects and trust for the exact resolved snapshot (even with a mock
subject), while an applicable Session or Always choice applies without forcing a
fresh prompt (workspace trust and per-run integrity rechecks still apply). A
mock subject with prompt or panel graders still makes paid judge calls and needs
approved credentials.
Review discloses setup commands, clone URLs/refs, judge configuration, credential
exposure, repeated-trial costs and the total wall-clock deadline. Setup can be
cached across trials by the native engine; do not promise independent resets.
Cancellation cannot undo arbitrary setup effects or remote writes.

An explicit `scoring.timeout` is a per-stimulus, per-trial grading budget, separate
from `defaults.timeout`. It requires full-engine mode and is preserved in
the snapshot and included in the host deadline. A grading timeout retains
completed checks and records unfinished grading as an error, never an ordinary
failing verdict or a pass. Vally 0.22+ uses must-pass grading: every grader is
blocking by default (`must_pass: true`), and informational checks opt out with
`must_pass: false`. Give every grader a slug `name` that is unique across the
entire eval file (not just within one stimulus), because `vally lint --strict`
rejects duplicate grader names across stimuli. Do not emit deprecated root
`scoring.threshold` or `scoring.weights`; configure judge score cutoffs per
grader with `config.threshold` on `prompt` or `panel` graders instead.

The profile delegates eval schema validation and grader and duration limits to
the selected Vally engine (subject to the 998-planned-trial saved-run limit,
the 512,000-byte original/resolved definition limit, and host timer capacity).
Scalar parameters, parameter matrices (`!zip`, product arrays, and
`name_suffix`), and `${KEY=default}` use the selected engine's interpolation and
resolution APIs, with eval sidecar values taking precedence over project
defaults. Values are resolved before reference capture and approval; literal
`$${...}` escapes retain native semantics. Changing either sidecar, the
definition, a captured input or the runtime invalidates a pending run.

Custom BYOK model and judge providers are not executable by this profile;
parameter matrices (`!zip`, product arrays, and `name_suffix`), local Git
worktrees, local project plugins, configured runner executors, remote HTTP/SSE
MCP servers, passthrough stdio MCP servers and multi-server MCP configurations
(up to 32 distinct servers) are executable in `vally-full-engine-v1` under the
shared three-choice run approval with full-engine effects and redacted secret
disclosure. Unsupported features are not automatically invalid evals. Do not drop
required features to fit a runner.
At execution, ordinary application environment values retain
the existing EVAL_/FIXTURE_/TEST_ policy; runtime settings and additional secrets
are not implicitly inherited. Windows shell execution requires short ordinary
local paths; an actionable path diagnostic is raised before approval.

Every completed trial is retained separately, including judge outcomes and
reported judge token usage when present. Missing judge usage and independently
unverified model or remote-source identity stay unknown. Native artifacts retain
the complete grader configuration/evidence. Strict matched-comparison metadata
is not issued for full-engine runs; inspect their individual saved evidence.

| Check | Native configuration | Bounded claim |
|---|---|---|
| `output-contains` | `substring`, optional `case_sensitive`, `negate` | Literal final output, not factual validity. |
| `output-matches` | `pattern`, optional `negate` | Final-output regex; anchor/escape exact task requirements. |
| `file-exists` | `path`, optional `negate` | Existence, not behavior. |
| `file-contains` | `path`, `value`, optional `negate` | Text in a bounded relative output file. |
| `file-matches` | `path`, `pattern`, optional `negate` | Regex in that file. |
| `completed` | No expected-value field | Completion, not business correctness. |
| `skill-invocation` | Exact `required` / `disallowed` names | Observed activation needs source/telemetry qualification. |
| `tool-calls` | `required` / `disallowed` object matchers | Exact identity/bounded string args; not successful or exactly-once execution. |
| `assistant-contains-tool-output` | Exact `tools` and `pattern` | Captured result later echoed, not necessarily correct state. |

## Code-task starter checks

For coding tasks that build or test a project, start with explicit `run-command`
graders for build, test, and optional run verification (requires full-engine
approval at run time). Pair them with behavioral assertions and Vally's built-in
`max-repeat` or `loop-outcome` graders when detecting repeated tool loops, rather
than relying on command exit alone.

For the bounded execution recipe, use types with `negate`, not negative aliases such as `file-not-exists`.
Optional grader `scope` is `parent` or `subagent`; omit for all agents.
Never guess `scope: all` or a runtime child ID.
The native validator owns grader syntax/identity rules; a host name-length
or uniqueness check is not evidence native Vally accepts that shape.

## YAML strings and regexes

Use literal YAML single-quoted
  strings (`'...'`) or block scalars (`|` / `>-`) for regex `pattern` values and
  multi-line `prompt` text so backslashes (`\b`, `\d`, `\s`) are not corrupted
  by YAML double-quote escape parsing. Keep regex patterns portable to standard
  JavaScript `RegExp` (avoid PCRE-only inline flags or unsupported lookbehinds) and
  validate every generated regex pattern before proposing the file.
## When authoring tools are unavailable

When no native or MCP authoring
  backend is exposed (such as a skills-only install in GitHub Copilot App or CLI),
  explain in one plain sentence that native Vally lint is unavailable in this
  session and proceed directly with the approved host-file creation flow instead
  of stopping at a backend error.

## Binding and source paths

Prefer `agent_environment` for new definitions. Native `environment` is a
deprecated alias supported for authoring: preserve its authored spelling unless
the user approves changing it. Reference capture normalizes it only in the
inspection copy, at root and stimulus levels, including named environments.
Supplying both spellings in one block is ambiguous and refused before lint.
Execution profiles require `agent_environment`; do not rename authored fields
solely to fit a runner without approval.
`skills` lists real skill directories, not SKILL.md files. `files` uses literal
`src`/`dest`; sources are final-eval-relative and destinations are disposable
workspace-relative. File staging is not native instruction/prompt activation.

Authoring mirrors explicit relative sources after native scalar parameter
resolution when needed for references. Named environments are inspected from captured project
configuration without changing the definition, and clone declarations are preserved without cloning.
File-backed (`file:`), local-path and network-share clone references are refused
before native lint: even static lint can canonicalize those paths. This is a
reference-safety limit, not the execution profile's HTTPS-only clone policy.
Provider/glob/absolute/outside references and complex YAML aliases/tags remain
unsupported for authoring. Preserve required configuration/context; do not
flatten or drop it for lint acceptance. Retain the unchanged draft for explicit
source review or a workflow supporting that context; a bound failed save cannot
be bypassed with another writer. Existing configuration/parameter sidecars remain
exact inputs, not secretly replaced empty files. Custom fields remain unchanged;
safe mirroring of known references does not certify every custom field's semantics.

## Unsupported essential measurement

The bounded profile does not accept multi-turn/attachments at execution,
command/setup/custom executors, plugins/simulation/Git environments,
`dest_root`, hidden `grading_environment`, remote MCP or native root-agent/
instruction/prompt selection.

Bounded-profile unsupported graders include command/program, semantic prompt/panel, diff,
transcript and metrics. Tool-call assertions do not provide sequence/count/
result filters, wildcard identity, nested/numeric args or arbitrary builtin-tool
proof. Preserve essential requirements as gaps instead of weaker substitutes.

## Evidence and approval

Authoring validation is static. It neither tests grader controls nor observes
subject use, outcome correctness or runtime readiness. Designed controls stay
unexecuted. No command, paid judge or model is automatic.

Begin/discovery does not create authoring metadata. Explicitly approved static
validation can create private staging/journal data and an owned temporary
workspace coordination guard, but publishes no eval/fixture outputs.
Confirmed cleanup releases ownership; uncertain process cleanup retains it.
This coordination is not a human-approval carrier or an OS sandbox.

The later Run workflow performs its own source/runtime checks and exact approval.
Declare actual case/trial/time/zero-retry enforcement. Total spend and internal
model requests are not hard-capped; required unenforceable hard policies must
be refused, not softened. Disposable workspaces are not OS/network sandboxes.
One attempt is not reliability, calibration or release-policy evidence.
