# stackradar-ai

StackRadar's plugin for AI agents: the StackRadar MCP server and skills for using it, packaged for each agent. It contains no code.

## Shared

- `.mcp.json`: the server, `https://stackradar.com/mcp/v1`. Claude Code and Codex both read this file.
- `skills/`: each skill folder must work when it is installed without the rest of the plugin. Refer to tools by their plain names, because each agent adds its own prefix.
- `assets/icon.png`: the icon for every agent, a square PNG of 512 to 2048 px. Each manifest points to it.

## Per agent

| Agent | Manifest | Marketplace |
|---|---|---|
| Claude Code | `.claude-plugin/plugin.json` | `.claude-plugin/marketplace.json` |
| Codex | `.codex-plugin/plugin.json` | `.agents/plugins/marketplace.json` |

To add an agent, add its manifest and reuse the shared files. Name an agent in shared text only where its behavior differs.

## Checks

```sh
claude plugin validate .
```

## Rules

- The skills describe what the server returns. When its tools change, change them.
- Keep the README and the descriptions general. Lists of tools, skills and features belong in the documentation on stackradar.com.
- Raise `version` in every plugin manifest with every release.
- `.codex-plugin/plugin.json` also holds the OpenAI listing: its text, and the review test cases. When a skill or tool changes, check that they still hold.
