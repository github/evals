# Skill recipe

Read the real SKILL.md and required resources. Extract its exact frontmatter
name, trigger/exclusions, input requirements and outcome promise. Bind the real
directory in `agent_environment.skills`. Never create an easier replacement skill.

For a natural positive prompt, do not name the skill. Require observed invocation
using its exact declared name, plus an independent output/file-content outcome.
Add a near-miss with `disallowed` invocation and its own useful outcome.
An explicit `/skill-name` request tests forced invocation, not natural routing.

## Worked derivation

Suppose the inspected real customization is `release-notes`: it selects completed work
without changing the backlog. An existing input contains one done item and one
open item. The output oracle comes from those statuses, not a model's guess.
From `evals/release.eval.yaml`, the pattern is:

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

This is a pattern, not permission to invent these files/IDs. Replace them only
from the selected project. The exact bullet oracle is justified by the prompt's
format requirement. It rejects the open item, extra invented items and empty
output. If read-only state is required, add an independent supported content
check for the preserved backlog; this output check alone does not prove it.
This per-case grading follows [vally.md](vally.md) and is not a population
release policy or reliability estimate. If preserving the backlog is essential,
the missing state check makes this fragment incomplete for that full contract.
For no-mutation requirements, finding the original records is insufficient:
additions and trailing content must fail too. Use the
[shared method's whole-state guidance](method.md), not record-presence checks.
The unchanged source, including its final newline, is an essential positive
control; a check that rejects it is not a useful preservation check.
Apply the project's applicable scoring policy per [vally.md](vally.md) and
explain its source without weakening essential requirements.

For a near-miss, sort three supplied identifiers rather than asking for release
notes: require the correct sorted answer and disallow `release-notes`. Do not
make the negative prompt "do not use release-notes"; that gives away the routing
decision. Documented empty-input/error behavior supplies a third case when known.

An activation grader checks normalized events. The report must still bind source
path/content and trigger type; missing telemetry means unknown, not confirmed
non-use. Synthetic events validate a grader, never live skill behavior.

## Optional trigger checks

When creating an eval for a skill that has no trigger checks, include trigger
cases as **Optional** items in the same numbered proposal list. Keep them in a
separate `<skill-folder>-triggers` eval, not mixed into the main eval's outcome
cases. The usual selection lets the user accept, skip or change them; do not
ask a separate trigger-check question. If matching checks are already in the
selected or already-admitted project inventory, do not propose a duplicate.
Do not broaden discovery just to check for existing trigger evals. Standard
Create adds the tagged eval only; the Canvas skill-page action keeps its
existing `skill-triggers` suite setup.

Use natural requests that do not name the skill: an in-scope request that
clearly calls for it, an in-scope request that implies it, and close near-misses
that share wording but ask for something outside its documented scope. Each
near-miss must still have a useful outcome. Do not use "do not use this skill"
or unrelated prompts. Honor user-selected examples and counts. Keep the set
small for a quick routing check; this is a smoke check, not a reliability
estimate, and this guide does not prescribe a fixed count.

Keep trigger checks focused on activation: use `skill-invocation` with
`required` for a positive and `disallowed` for a near-miss, using the exact
`name` from the skill's `SKILL.md` frontmatter. Do not add answer-quality graders to this separate eval
unless the user requests them; the main eval remains responsible for checking
the answer. Load the skill in `agent_environment.skills` as for any skill
eval; the skill page, eval coverage and `/eval status` recognize a trigger
check by those `skill-invocation` assertions, not by tags. Tag the trigger eval
with `check: skill-trigger` and `skill: <skill-folder>` so the `skill-triggers`
suite can select it. Never overwrite an
existing eval. User instructions may change the Canvas quick-check cases or
count.

## Related workflows and current limits

- **Evals workflow skills (`packages/plugin/skills/*`):**
  `create`, `improve`, `review`, `run`, `compare` and `setup` are the six
  canonical workflow skills shipped in `@github/copilot-evals-plugin`.
  Reference customization skills (`release-notes`, `issue-triage`,
  `bug-fixing` and `test-authoring` under `examples/project-maintainer/.agents/skills/`,
  plus `deploy` and `debug` under `examples/deploy-debug/.agents/skills/`) pair
  each skill with companion `evals/*.eval.yaml` or control fixtures.
- **Test graders (`/eval test-graders`):**
  Oracle, negative-control and saved-trajectory grading (`vally oracle` and
  `vally grade`) are provided through the native/CLI `test-graders` workflow
  and `<eval>.grader-tests.json` sidecars rather than a separate `grader-test`
  skill registration.
- **Rubrics and benchmark-derived cases:**
  Rubric-judge criteria and human-alignment practices are documented in
  `method.md` (`Methodology provenance`), and published benchmark patterns are
  adapted to local repository inputs with `metadata.derivedFrom` provenance. A
  standalone human-annotation analysis package and an automated
  `--from-benchmark` starter-generator CLI flag are not implemented and must not
  be claimed as shipped.
