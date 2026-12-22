# Create authoring details: tags, discovery, failed turns, and Canvas handoff

Use this reference alongside `create/SKILL.md` for optional tags, MCP/host
discovery, turning a failed turn into a regression case, optional Canvas review,
and Run continuation.

## Optional tags and destination

- Keep tags optional. If pairing optional tags with case selection in
  `ask_user`, present the proposed cases per `guidance/authoring/method.md`
  first. When asking about tags (during or right after Create when
  tags were not preselected), use a concise 1-2 sentence Markdown structured
  question (`ask_user`) with 3 choices: **Use recommended tags (...)
  (Recommended)** (aligning with `.vally.yaml` `organization.suites` filters
  first, otherwise 1-3 reusable cross-cutting dimensions such as `kind`, `lane`,
  `area`; never propose redundant 1:1 `skill: <skill-name>` echo tags), **Add
  custom tags (`key: value`)**, or **No tags**.
- CLI Create collects **No tags**, **Enter tags**, or **Use tags from a suite
  filter** before generation; for already-agreed tags in chat, write the agreed
  literal `tags` map directly in the draft YAML (omit `tags` when no tags are
  chosen). When `requestedTags` is bound, retain it exactly without asking
  again. Never scan other evals or list project-wide tags. Put agreed tags in
  the draft, never a `suite` field.
- Inside an attached repository or project folder, keep new eval and fixture
  files inside that project under the bound `outputDirectory`, otherwise where
  **Where new files go in a project folder** below says. Do not silently edit
  existing configuration or redirect an existing request.
- After complete save, report the saved paths, applied tags, case exceptions,
  and any remaining unresolved selection concisely. Never automatically trigger
  Setup, CI, or retagging.
- When the eval's role is clear (or the user states it), set top-level
  `type: capability` (hard hill-climbing benchmarks) or `type: regression`
  (CI safety nets), following the `type: regression` strict-lint rules in
  `guidance/authoring/vally.md`. When tagging individual stimuli by difficulty
  (`stimuli[].tags.difficulty: easy | medium | hard`), combine human judgment
  with empirical complexity rather than relying on pure LLM guesses.

## Where new files go in a project folder

Use these rules when a project or session folder is attached (a bound
`outputDirectory` from a Canvas or command handoff still wins). Canvas uses the
same rules through Runtime, so chat and Canvas agree.

- **The folder has `.vally.yaml`:** follow it. Save new evals under its
  `paths.evals` folder and name them to match `paths.evalFilenames`. For any key
  it omits, use Vally's own built-in value (`paths.evals`: `evals`,
  `paths.evalFilenames`: `eval.yaml` or `eval.yml`, `paths.skills`: `skills`,
  `paths.results`: `vally-results`), never the Evals defaults below. More than
  one eval folder, or a pattern, needs one explicit destination choice.
- **No `.vally.yaml`:** use the Evals defaults, relative to the folder:
  - Skill: `.github/skills/<skill-name>/SKILL.md`. Custom agent:
    `.github/agents/<name>.agent.md`. Prompts and instructions:
    `.github/prompts/<name>.prompt.md` and
    `.github/instructions/<name>.instructions.md`.
  - Eval: `evals/<customization-or-topic-name>/<case>.eval.yaml`, named after
    the customization it tests (or the topic for a general prompt or workflow).
  - Eval fixtures: `evals/<customization-or-topic-name>/fixtures/`.
  - List this new `.vally.yaml` among the files to save, so lint, run and Canvas
    find everything:

    ```text
    paths:
      evals: ["evals"]
      skills: [".github/skills"]
      results: "vally-results"
      evalFilenames: ["*.eval.yaml"]
    suites:
      all:
        description: "All discovered evals"
        filter: {}
    ```
- **Keep an existing layout:** if the folder already uses `.agents/skills/`,
  `.claude/skills/`, `skills/`, another eval folder, or evals inside skill
  folders, save next to what is there (and list that folder in the new
  `.vally.yaml`).
- **File names:** with a `*.eval.yaml`-style pattern, save
  `<eval-folder>/<customization-or-topic-name>/<case>.eval.yaml`. When only
  literal names such as `eval.yaml` are allowed, save
  `<eval-folder>/<customization-or-topic-name>/<case>/eval.yaml` (or
  `<eval-folder>/<customization-or-topic-name>/eval.yaml` for a single case).
  Use lowercase kebab-case folder and file names.
- Results stay in Vally's native output folder, never inside a skill folder.
- Create only missing pieces, only in the folder the user chose. Never
  overwrite or edit existing files, including an existing `.vally.yaml`.

## Standalone chats without a project folder

When no project folder is attached (for example, a standalone Copilot App chat
or an unmapped session directory such as home or chat session files):

- **Never silently save a skill or eval into chat session files**
  (`~/.copilot/session-state/...` or `~/.copilot/chats/...`). Copilot never
  loads skills from chat session files, so saving a skill there does not add it
  to the user's Copilot setup.
- **Ask where to save first (`ask_user`):** Before writing files, explain where
  each choice saves files and whether the skill will be available across
  projects:
  1. **Personal Copilot location (Recommended when no project is attached):**
     If the user explicitly asked to scaffold a new personal skill, save it to
     `~/.copilot/skills/<skill-name>/SKILL.md` (loaded across all projects in
     Copilot CLI, Copilot App, and VS Code; `~/.agents/skills/<skill-name>/SKILL.md`
     is also supported for cross-agent personal skills). Save the eval in its
     isolated personal eval workspace at
     `~/.copilot/evals/workspaces/<skill-name>/evals/<eval-name>.eval.yaml`
     (never inside the skill directory or `~/.copilot/installed-plugins/`), and
     reference the personal skill in `agent_environment.skills` using its
     personal skill path (for example `~/.copilot/skills/<skill-name>` or
     `~/.agents/skills/<skill-name>`). An eval that tests no specific skill (for
     example a general prompt or workflow) defaults to
     `~/.copilot/evals/workspaces/<topic-name>/evals/<eval-name>.eval.yaml`.
  2. **An existing project folder:** Open a project session or switch with
     `/cwd` to that repository so the skill and eval stay scoped to that repo.
  3. **Draft only in chat:** Show the proposed YAML in chat without writing
     files to disk (not loaded by Copilot).
- **Lint, Canvas, and Run support:** Validate saved files inside
  `~/.copilot/skills/<name>`, `~/.agents/skills/<name>`, or
  `~/.copilot/evals/workspaces/<name>` with `lint_eval` (`copilotEvals_lint` in
  VS Code) using the exact saved path (full path or `~/...`). Never fall back to
  running `vally` directly in the shell if linting fails or is unavailable;
  report the exact diagnostic instead. In Copilot CLI and Copilot App, run,
  review, and test checks for the saved eval right in the same chat by passing
  its full path (or `~/...`) inside `~/.copilot/evals/workspaces/<name>` as the
  `run_eval`, `review_evals`, or `test_eval_checks` target; the chat's folder
  does not change, and the normal run approval (Allow once, Allow for this
  session, or Always allow) still applies. The first run creates any missing
  workspace pieces (the `evals` folder and a default `.vally.yaml`) and never
  rewrites an existing `.vally.yaml`. `/eval canvas` also lists personal eval
  workspaces and personal skills on its start screen. Standalone MCP does not
  run evals or create folders from chat.

## Customization discovery (MCP and host search)

- Without a preselected customization, help the user choose before asking for a path.
- When a Canvas or command handoff supplies a `requestId` and context block, its
  bound project, `targetAsset`, `outputDirectory`, `requestedTags`, and criteria
  are authoritative. Never invent a `requestId`.
- With `evals_inventory`, use `{}` for the first startup-approved inventory
  (reuse its `workspaceId` on later rescans), follow every `nextCursor` with
  `{workspaceId, cursor}` without resending `query`/`kind`, and present all
  exposed choices grouped as Skills, Agents, Instructions, Prompts, Tools, MCP
  servers, and Evals (with number, short name, relative path, provenance when
  supplied, source hash, entryKey when present, and handle). State
  observed/matched/exposed totals, issues, limits, and truncation; never claim
  all machine customizations. Read the chosen source via `evals_read_definition` with
  its exact `{inventoryId, handle}` (or `{path}`) before proposing cases.
- Without an inventory tool, use legitimate host file search only in approved
  project/configured roots (never user home, credentials, `.git`, session logs,
  or unapproved parent roots). Offer **Enter another customization path...** only after
  discovery/selection or an explicit request.
- Pass already supplied requirements in the CLI `brief` field; use an empty
  brief to request a source-grounded starting point instead of repeating an
  intent questionnaire.

## Direct workspace and standalone MCP saves

- Missing MCP or native validation tools must not turn a create request into a
  draft; honor an explicit draft-only request, otherwise review the exact files
  and create them directly with ordinary host `create` tools (no overwrites)
  under normal host tool permissions, without adding chat confirmations for
  setup, validation, or saving. Report **saved, not native-validated** (`Not
  run`) when native validation is unavailable.
- On standalone MCP (`evals_*` without workspace file tools), validate existing
  saved workspace files via `evals_lint` (`{targetPath}`) and present proposed new
  definitions clearly as **Draft only** without claiming saved files. List the
  exact project-relative path for each draft file using **Where new files go in
  a project folder** (including a new `.vally.yaml` when the folder has none) so
  the user can save them there.

## Turning a real bug, PR, or failed turn into a regression case

For a request to turn a real bug, pull request, failed chat, CLI, or saved-run
trial into a saved regression case:

- Redact secrets and tokens (`[REDACTED]` for recognized tokens, credentials,
  and URL userinfo).
- Use only the explicitly provided issue/PR/requirements, visible turns
  confirmed by the user, or failed trial inputs, never silent background
  transcript scraping.
- State host conversation-extraction boundaries explicitly when raw chat history
  is unavailable, and have the user confirm the expected outcome against the
  customization's documented scope before drafting or saving (enforcing manual
  curation rather than blind synthetic generation).

## Canvas and chat

Chat authoring saves with ordinary host file tools; never hand an unsaved bundle
to Canvas. Canvas **Create** saves files directly on **Save** without drafts,
review steps or save approvals, and Canvas **Send to Copilot** only asks Copilot
to generate an eval or customization. After a complete save, offer **View saved eval in
Canvas** only when the host exposes a canvas-opening tool; open it with
`projectPath` and the exact `savedEvalPath`, never `files`. Declining, an
unsupported host or a failed opening leaves the save complete.

## Post-save Run continuation and process limits

- After confirmed complete saving, honor an explicit Run continuation in the
  original request through the Run skill and its separate approval; report an
  unsupported host capability rather than silently dropping it. Otherwise offer
  **Run this eval now?** only when supported; CLI saving alone ends at saved
  files with a suggested `/eval run`, not automatic execution.
- On MCP hosts with workspace file tools, when the user answers Yes to run a
  saved eval, refresh `evals_inventory`, match one exact saved eval by path and
  source hash, and call `evals_run` with explicit authentication so it prepares
  the full canonical run review and separate host approval. Partial, cancelled,
  or failed saves must not offer Run until the bundle is complete and checked.
- When the task or host forbids processes, use authorized native file readers;
  read-only shells still execute processes (including hash, byte-count, BOM, and
  newline checks). Normalized text is not raw-byte proof: disclose the gap
  instead of starting an unauthorized process.
