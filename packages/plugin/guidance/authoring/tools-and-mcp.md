# Tool and MCP recipe

Inspect the static schema, server entry, and contract needed for expected results without connecting to or starting the server during authoring. A VS Code-provided tool is not automatically a tool inside Vally's Copilot SDK executor, and built-in host tools are not automatically available in the configured eval executor, so avoid asserting host-specific built-in tool names when grading outcomes.

The bounded Node recipe supports one owned local Node stdio server and one case per run: use the configured Node executable, an absolute in-root built JS entry, declared `agent_environment.files` (final-relative `src`), and an in-root `cwd`. Never invent paths, build code, run `npm`/`npx`, or add setup; state missing bundle prerequisites instead.

Python, `uv run`, `uvx`, remote HTTP/SSE MCP, passthrough stdio MCP (such as `npx` or custom CLIs), and up to 32 deduplicated MCP servers (stimulus-wins overrides) run under `vally-full-engine-v1` and the shared three-choice run approval (with redacted URL/header/arg/env secrets in previews and logs). Preserve the real server config, arguments, `cwd`, environment, and local files (`agent_environment.files`; `dest_root: assets` is unsupported in this separate service workspace; duplicate destinations fail). Multi-case/trial runs share local service copies and do not reset remote or passthrough servers; split evals when isolated state is required.

Literal server env keys need not use `EVAL_`/`FIXTURE_`/`TEST_` prefixes; credential and runtime-policy overrides stay unsupported. Hosts must already have Python and `uv`/`uvx`; preparation inspects executables without running them or installing packages. `uv`/`uvx` downloads only occur during an approved run with owned caches/metadata boundaries (preventing parent workspace inheritance; `uv run` may write a sanitized `uv.lock` in the copy without mutating declared lockfiles). Missing runtimes or dependencies are run-time errors, not authoring blockers.

Use `agent_environment.mcpServers` (`type: stdio`, `command`, `args`, `cwd`, optional env, 5s/15s timeout in bounded Node mode) with anchored tool names and string args:

```yaml
graders:
  - type: tool-calls
    name: intended-read
    config:
      required:
        - name: '^work-items-get_item$'
          args:
            id: '^ITEM-101$'
  - type: assistant-contains-tool-output
    name: observed-title
    config:
      tools:
        - work-items-get_item
      pattern: '(Expected fixture title)'
  - type: output-contains
    name: correct-status
    config:
      substring: done
```

Replace names and values from actual sources. Neither a tool request nor an echoed result proves a mutation worked; preserve unexecutable state oracles as execution gaps. Test documented errors with a separate case using missing fixture input.

For deterministic or flaky tool/MCP responses, use `stimuli[].simulation` (`tool_overrides`, `max_iterations`, or `vally simulate record`) under full-engine mode instead of custom mock wrappers. Pattern overrides without a `default` pass unmatched calls live; simulated calls test agent handling rather than live backend state. Bounded Node mode cannot prove pure MCP non-use; use full-engine mode for routing non-use tests. Unsupported here: third-party state reset, nested/numeric arg proofs, ordering/count proofs, and display-name source binding.

## MCP tool trigger checks

For trigger checks on one `targetMcpTool`, create a separate `runs: 1` eval with no setup:
- Copy `agent_environment.mcpServers.<serverName>` from `serverConfigPath` verbatim, translating `type` only as needed (`local` or `command`-only to `stdio`; `url`-only to `http`). Stop and tell the user instead of copying literal secrets.
- Match the exact runtime tool name with an anchored regex (`'^<runtimeToolName>$'`); use a recorded run if unknown, never guess shortened names.
- Grade positives with `tool-calls` `config.required` and close near-misses with `config.disallowed`. Missing call evidence is never a pass; mark bounded-Node near-misses unsupported/unknown unless MCP calls are reliably recorded.
