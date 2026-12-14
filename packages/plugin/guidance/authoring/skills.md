# Skill recipe

Read the real `SKILL.md` and required resources to extract its exact frontmatter `name`, trigger/exclusions, inputs, and outcome promise. Bind the real directory in `agent_environment.skills`; never create an easier replacement skill.

For a natural positive prompt, do not name the skill. Require observed invocation using its exact declared name plus an independent output/file-content outcome. Add a near-miss with `disallowed` invocation and its own useful outcome (an explicit `/skill-name` prompt tests forced invocation, not natural routing).

## Worked derivation

Example for `release-notes` (selects completed work from `backlog.json` without editing it; one done item `PM-101`, one open item `PM-102`):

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

## Optional trigger checks

When creating an eval for a skill without trigger checks, include trigger cases as **Optional** items in the same numbered proposal list for a separate `<skill-folder>-triggers` eval (never mixed into the main eval or a separate question). If matching checks are already in the selected or already-admitted project inventory, do not propose a duplicate. Do not broaden discovery just to check for existing trigger evals.

Use natural prompts (no skill name): direct in-scope, implied in-scope, and close near-misses with useful outcomes. Honor user-selected examples and counts; this guide does not prescribe a fixed count. Use `skill-invocation` (`required` / `disallowed` with exact frontmatter `name`) and load the skill in `agent_environment.skills`. Do not add answer-quality graders to this separate eval unless requested. Tag it with `check: skill-trigger` and `skill: <skill-folder>` for the `skill-triggers` suite; never overwrite an existing eval.

## Related workflows and current limits

- **Workflow skills (`packages/plugin/skills/*`):** `create`, `improve`, `review`, `run`, `compare`, and `setup`. Sample customization skills live under `examples/project-maintainer/.agents/skills/` and `examples/deploy-debug/.agents/skills/`.
- **Test graders (`/eval test-graders`):** Oracle, negative-control, and saved-trajectory checks (`vally oracle`, `vally grade`, `<eval>.grader-tests.json`) run via `test-graders`, not a separate skill.
- **Benchmark adaptation:** Adapt rubric/benchmark patterns to local inputs with `.vally.yaml` passive metadata (`metadata.derivedFrom` in `.vally.yaml` or `suites.<name>.metadata`, never top-level `metadata:` in `*.eval.yaml`). A standalone human-annotation package and an automated `--from-benchmark` starter-generator CLI flag are not implemented and must not be claimed as shipped.
