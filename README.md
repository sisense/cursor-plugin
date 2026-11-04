# Sisense

Cursor plugin that connects agents to your Sisense tenant through the hosted Sisense [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://mcp.sisense.com/mcp`.

Agents can browse the data models and fields you already have access to, ask analytics questions in plain language, build charts and dashboards, and inspect and run existing Pulse workflows.

## Install

Run `/add-plugin sisense` in chat, or open **Cursor Settings → Plugins**, search for **Sisense** and install it.

The first time an agent uses a Sisense tool, Cursor opens a browser window to sign in to Sisense. No client ID, secret or API key is needed: the server supports OAuth dynamic client registration.

A Sisense account on a cloud instance is required.

## MCP

```json
{
  "mcpServers": {
    "sisense": {
      "type": "http",
      "url": "https://mcp.sisense.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does | Writes |
| --- | --- | --- |
| `loadSkill` | Loads usage guidance for the other tools | No |
| `getDataSources` | Lists the data models you can access | No |
| `getDataSourceFields` | Lists the fields in a data model | No |
| `getDataPreview` | Returns sample rows | No |
| `buildQuery` | Runs a natural-language analytics query | No |
| `buildChart` | Builds a chart from a query | No |
| `buildDashboard` | Builds a dashboard | No |
| `evaluatePulse` | Runs an existing Pulse workflow now and sends its notifications if the condition is met | **Sends notifications** |
| `inspectPulse` | Reads a Pulse workflow | No |

## Security

Every request runs as the signed-in user. The server acts only within that user's Sisense permissions and never reaches another customer's tenant. `evaluatePulse` sends notifications that cannot be unsent and carries the MCP `destructiveHint` annotation. Creating or editing Pulse workflows is not available in this release.

## Docs

- Sisense MCP server: https://docs.sisense.com/main/SisenseLinux/mcp-server.htm
- Model Context Protocol: https://modelcontextprotocol.io

## License

MIT
