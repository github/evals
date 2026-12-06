# Create authoring details: tags, discovery, capture, and Canvas handoff

Use this reference alongside `create/SKILL.md` for optional tags, MCP/host
discovery, `/eval capture`, optional Canvas review, and Run continuation.

## Optional tags and destination

- Keep tags optional. When asking about tags (during or right after Create when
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
- Use the bound `outputDirectory` (or single configured eval directory; `evals`
  is the fallback). Multiple or nonliteral paths need one explicit destination
  choice. Do not silently edit configuration or redirect an existing request.
- After complete save, summarize returned `organization` advice (and any
  `tagReturn` suite or tag outcome) with saved paths/tags, case exceptions, and
  any remaining unresolved selection, and do not ask about suites or tags again
  once `tagReturn` is recorded. Never automatically trigger Setup, CI, or
  retagging.

## Asset discovery (MCP and host search)

- Without a preselected asset, help the user choose before asking for a path.
- When a Canvas or command handoff supplies a `requestId` and context block, its
  bound project, `targetAsset`, `outputDirectory`, `requestedTags`, and criteria
  are authoritative (`backendProfile` describes execution only). Never invent a
  `requestId`.
- With `evals_inventory`, use `{}` for the first startup-approved inventory
  (reuse its `workspaceId` on later rescans), follow every `nextCursor` with
  `{workspaceId, cursor}` without resending `query`/`kind`, and present all
  exposed choices grouped as Skills, Agents, Instructions, Prompts, Tools, MCP
  servers, and Evals (with number, short name, relative path, provenance when
  supplied, source hash, entryKey when present, and handle). State
  observed/matched/exposed totals, issues, limits, and truncation; never claim
  all machine assets. Read the chosen source via `evals_read_definition` with
  its exact `{inventoryId, handle}` (or `{path}`) before proposing cases.
- Without an inventory tool, use legitimate host file search only in approved
  project/configured roots (never user home, credentials, `.git`, session logs,
  or unapproved parent roots). Offer **Enter another asset path...** only after
  discovery/selection or an explicit request.
- Pass already supplied requirements in the CLI `brief` field; use an empty
  brief to request a source-grounded starting point instead of repeating an
  intent questionnaire.

## Backend-absent and standalone MCP saves

- Missing MCP or native authoring tools must not turn a create request into a
  draft; neither should pre-binding `unsafe-storage` (before binding a
  `requestId` or starting any save) or an explicit user request to write
  directly in their worktree. Honor an explicit draft-only request; otherwise
  review the exact files and create them with ordinary host `create` tools
  (no overwrites) under normal host permissions, without another Evals
  confirmation. Report **saved, not native-validated** (`Not run`) when native
  validation is unavailable. Never switch writers on a bound `requestId` or
  bypass a started, partially saved, cleanup-uncertain, or validation-rejected
  backend transaction.
- For a returned `host: cli` context (or interactive host file tools), show the
  proposed file summary and create the new files directly under the host's tool
  permission policy. Do not add chat confirmations for setup, validation, or
  saving.
- On standalone MCP (`evals_*` without workspace file tools), validate existing
  saved workspace files via `evals_lint` (`{path}`) and present proposed new
  definitions clearly as **Draft only** without claiming saved files.

## Capturing a failed turn (`/eval capture`)

For `/eval capture` or a request to turn a failed chat, CLI, or saved-run trial
into a saved regression case:

- Redact secrets and tokens (`[REDACTED]` for recognized tokens, credentials,
  and URL userinfo).
- Use only the explicitly provided requirements, failed trial inputs, or form
  inputs, never silent background transcript scraping.
- State host conversation-extraction boundaries explicitly when raw chat history
  is unavailable, and confirm expected behavior against the asset's documented
  scope before drafting or saving.

## Optional Canvas review

After showing the bundle, offer **Open Evals Canvas** only when the host exposes
a canvas-opening tool and the registered `copilot-evals` canvas with a `files`
opening input. Wait for the user to choose the action. Open it within the
current session with `{files: [{relativePath, content, kind}]}` containing the
exact eval and inert fixture bytes. Omit `projectPath`; do not create or switch
sessions. Opening **Create** loads in-memory drafts without validation, saving,
or running. If an existing draft blocks opening, ask whether to keep or discard
it; never silently replace it. Declining, an unsupported host or a failed
opening leaves the full chat workflow available. After handoff, review,
validate, and save in Canvas; do not also invoke an agent save operation unless
separately requested.

## Post-save Run continuation and process limits

- After confirmed complete saving, honor an explicit Run continuation in the
  original request through the Run skill and its separate approval; report an
  unsupported host capability rather than silently dropping it. Otherwise offer
  **Run this eval now?** only when supported; CLI saving alone ends at saved
  files with a suggested `/eval run`, not automatic execution.
- With MCP `runOffer`, on Yes refresh inventory, match one exact saved eval by
  path and source hash, and call `evals_run` with explicit authentication so it
  prepares the full canonical run review and separate host approval. Partial,
  cancelled, failed, or cleanup-uncertain saves must not offer Run until
  recovery and fresh checks pass.
- When the task or host forbids processes, use authorized native file readers;
  read-only shells still execute processes (including hash, byte-count, BOM, and
  newline checks). Normalized text is not raw-byte proof: disclose the gap
  instead of starting an unauthorized process.
