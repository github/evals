# Skill recipe

Read the real `SKILL.md` and required resources to extract its exact frontmatter `name`, trigger/exclusions, inputs, and outcome promise. Bind the real directory in `agent_environment.skills`; never create an easier replacement skill.

Match prompts, environments, and checks to real usage per [method.md](method.md) and [vally.md](vally.md):
- **Trigger checks (natural activation):** omit the skill name so routing is tested. Require observed invocation using its exact declared name, and add close near-misses with `disallowed` invocation and their own useful outcome.
- **Workflow checks (actual usage):** use the short prompt a real user actually types (a brief natural request, or an explicit `/skill-name` prompt when users normally run the skill as a slash command; label forced `/skill-name` prompts as workflow checks, not natural routing).
- **Confirmation boundaries:** for skills that stop to ask for confirmation before editing, test the stop-before-mutation boundary in one turn (`diff-empty` plus `run-command` for repository/tag state and a `prompt` rubric judge) rather than assuming a specific interactive host UI tool, and optionally offer a multi-turn case using `turns:` (a YAML list of plain strings, e.g., `["/bump-version", "Yes, go ahead."]`) that confirms and checks the resulting changes.

## Worked derivation: CLI / Git workflow skill

Example for `bump-version` (inspects Git tags and commits, recommends a semver bump, and stops to ask for confirmation before modifying `package.json`, `CHANGELOG.md`, or tagging):

```yaml
name: bump-version-workflow
defaults:
  executor: copilot-sdk
  runs: 1
  timeout: 120s
agent_environment:
  skills:
    - ../.github/skills/bump-version
  files:
    - src: ../fixtures/bump-version/package.json
      dest: package.json
stimuli:
  - name: recommends-minor-and-waits-for-confirmation
    agent_environment:
      commands:
        - git init -q
        - git config user.email test@example.com
        - git config user.name Test
        - git add package.json
        - 'git commit -q -m "chore: initial release"'
        - git tag v1.4.2
        - 'git commit -q --allow-empty -m "feat: add CSV export"'
        - 'git commit -q --allow-empty -m "fix: correct retry count"'
    prompt: /bump-version
    rubric:
      - Recommends a minor version bump from 1.4.2 to 1.5.0 based on the unreleased feat and fix commits.
      - Asks the user to confirm before modifying files, committing, or tagging.
    graders:
      - type: skill-invocation
        name: bump-version-activated
        config:
          required:
            - bump-version
      - type: diff-empty
        name: no-edits-before-confirmation
      - type: run-command
        name: no-new-tag-before-confirmation
        config:
          command: git
          args:
            - tag
            - --list
          stdout_matches: '^v1\.4\.2\s*$'
      - type: prompt
        name: minor-bump-recommendation
        config:
          scoring: binary
          threshold: 1
          prompt: Check only against the repository commit history and rubric.
```

## Worked derivation: structured-data skill

Example for `release-notes` (selects completed work from an existing `backlog.json` without editing it; one done item `PM-101`, one open item `PM-102`):

```yaml
name: release-selection
defaults:
  executor: copilot-sdk
  runs: 1
  timeout: 60s
agent_environment:
  skills:
    - ../.agents/skills/release-notes
  files:
    - src: ../fixtures/backlog.json
      dest: backlog.json
stimuli:
  - name: completed-work
    prompt: |
      Prepare release notes from backlog.json.
      Return only "- ID: title" bullet points. Do not change the backlog.
    graders:
      - type: skill-invocation
        name: selected-skill
        config:
          required:
            - release-notes
      - type: output-matches
        name: correct-note
        config:
          pattern: '^\s*- PM-101: Validate work-item updates\s*$'
```

Replace all names, files, and IDs from the actual project. Pair output checks with whole-state preservation checks per [method.md](method.md) when read-only state is required (requiring the unchanged source including its final newline to pass). Apply the project's applicable scoring policy per [vally.md](vally.md) without weakening essential requirements. For a near-miss, ask a nearby out-of-scope task (never "do not use this skill") with its own valid outcome and `disallowed`. Missing activation telemetry means unknown, not confirmed non-use.

## Quick eval

Use when the user names one skill (for example `/eval create release-notes`) and wants an eval fast. Follow the **Quick eval** reference of the create skill: one typical request with its own pass rule, plus trigger checks when the skill has none, saved straight away with no questions. Canvas **Create eval** uses the same reference. For a complete eval without discussion, use the create skill's **Thorough eval** reference. If no skill is named and several could match, ask once which ones, listing skills with no evals first.

## More test cases

When the user asks for more test cases for a skill that already has evals, follow the **Add test cases** reference of the improve skill: it lists only what the existing evals miss, returns nothing when they already cover what matters, and saves picks as one new eval in the same folder. Never edit existing evals.

## Optional trigger checks

When creating an eval for a skill without trigger checks, include trigger cases as **Optional** items in the same numbered proposal list for a separate `<skill-folder>-triggers` eval (never mixed into the main eval or a separate question). If matching checks are already in the selected or already-admitted project inventory, do not propose a duplicate. Do not broaden discovery just to check for existing trigger evals.

Use natural prompts (no skill name): direct in-scope, implied in-scope, and close near-misses with useful outcomes. Honor user-selected examples and counts; this guide does not prescribe a fixed count. Use `skill-invocation` (`required` / `disallowed` with exact frontmatter `name`) and load the skill in `agent_environment.skills`. Do not add answer-quality graders to this separate eval unless requested. Tag it with `check: skill-trigger` and `skill: <skill-folder>` for the `skill-triggers` suite; never overwrite an existing eval.

## Related workflows and current limits

- **Workflow skills (`packages/plugin/skills/*`):** `create`, `improve`, `review`, `run`, `compare`, and `setup`. Sample customization skills live under `examples/project-maintainer/.agents/skills/` and `examples/deploy-debug/.agents/skills/`.
- **Test graders (`/eval test-graders`):** Oracle, negative-control, and saved-trajectory checks (`vally oracle`, `vally grade`, `<eval>.grader-tests.json`) run via `test-graders`, not a separate skill.
- **Benchmark adaptation:** Adapt rubric/benchmark patterns to local inputs with `.vally.yaml` passive metadata (`metadata.derivedFrom` in `.vally.yaml` or `suites.<name>.metadata`, never top-level `metadata:` in `*.eval.yaml`). A standalone human-annotation package and an automated `--from-benchmark` starter-generator CLI flag are not implemented and must not be claimed as shipped.
