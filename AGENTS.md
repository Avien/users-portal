# Agent instructions

Read [CLAUDE.md](CLAUDE.md) before editing. It defines the workspace layout, naming conventions, and architecture rules. See the [agentic workflow](docs/agentic-workflow.md) for repository Skills and review tooling.

- Preserve the shared Users/Orders contracts and Nx module boundaries. Keep Angular, React, and Vue implementations idiomatic to each framework.
- Before changing a shared contract, the MFE composition, or CI, explain the proposed change and affected consumers, and get approval for the plan.

## Validation

From the repository root, use the scripts in [package.json](package.json) that match the affected code:

| Area | Command |
| --- | --- |
| Angular | `npm run validate:angular` |
| React | `npm run validate:react` |
| Vue | `npm run validate:vue` |
| Business Agent or shared Orders server | `npm run validate:business-agent` |

For shared changes, check each affected consumer. For documentation changes, check the diff and link targets. In the handoff, report what you verified and what remains unchecked.
