# Delegated agent recipe

Stage the real profile via `agent_environment.files` (eval-relative `src`, `dest` such as `.github/agents/release-manager.agent.md`). Use its exact frontmatter name (filename fallback only when unnamed) without stripping profile fields.

With no verified native root-agent selector, ask the parent to delegate synchronously and label this forced delegation rather than natural routing. Include dependent real skills only when needed.

```yaml
graders:
  - type: tool-calls
    name: intended-agent
    scope: parent
    config:
      required:
        - name: '^task$'
          args:
            agent_type: '^Release Manager$'
  - type: completed
    name: child-completed
    scope: subagent
  - type: output-matches
    name: child-correct-answer
    scope: subagent
    config:
      pattern: '^\s*- PM-101: Validate work-item updates\s*$'
```

Derive expected outputs from real task data and escape regex punctuation in agent names. Matching `task` does not prove exactly-once delegation or child correctness; multiple children make generic `subagent` checks ambiguous. Require an independent outcome in every case, report unsupported child isolation, and never install or launch Copilot runtimes during authoring.
