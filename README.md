# StackRadar for AI agents

Connects your coding agent to [StackRadar](https://stackradar.com), so it can use what StackRadar knows about your dependencies while it works on your code.

You need a StackRadar account that belongs to an organization.

## Install

### Claude Code

```text
/plugin marketplace add stackradar/stackradar-ai
/plugin install stackradar@stackradar
```

Then run `/mcp`, pick `stackradar` and sign in.

### Codex

```bash
codex plugin marketplace add stackradar/stackradar-ai
codex plugin add stackradar@stackradar
codex mcp login stackradar
```

### Other agents

Connect to the [StackRadar MCP server](https://stackradar.com/docs/mcp-server), then install the skills:

```bash
npx skills add stackradar/stackradar-ai
```

## Use

Ask your agent, for example, "What should we fix first?"

The [documentation](https://stackradar.com/docs/mcp-server) covers what your agent can access and how to disconnect it.

## Help

[Contact us](https://stackradar.com/contact), or report a security issue as described in [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE)
