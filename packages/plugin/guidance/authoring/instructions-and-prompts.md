# Native instructions and prompt customizations

The bounded runner has no verified instruction-loading or prompt-expansion adapter; staging `.github` instructions or `AGENTS.md` is rejected at execution and file presence does not prove loading.

Read the customization to design the contract and cases, but mark native execution **unsupported**. Never convert instructions into a synthetic skill, rename prompts to docs, paste frontmatter as a prompt, or invent a root-agent selector. Retain required config and disclose authoring-context limits.

If the user explicitly requests a resolved-text experiment instead of native activation, note that they measure different things rather than silently broadening the runner profile. Compositions (such as a skill plus a delegated agent) are supported only as far as each component's real binding and observations are supported.
