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
      "url": "https://mcp.sisense.com/mcp"
    }
  }
}
```

## Tools

Which tools are available depends on what your Sisense administrator has enabled for your tenant, so your instance may expose fewer than are listed here.

### Data

| Tool | What it does | Writes |
| --- | --- | --- |
| `loadSkill` | Loads usage guidance for the other tools | No |
| `getDataSources` | Lists the data models you can access | No |
| `getDataSourceFields` | Lists the tables, columns, formulas and joins of one data model | No |
| `getDataPreview` | Lists the distinct values stored in one text column, so filters match real data | No |
| `buildQuery` | Runs a natural-language analytics query and returns rows | No |

### Charts

`createWidget` turns a query into a chart; the rest revise an existing one.

| Tool | What it does | Writes |
| --- | --- | --- |
| `createWidget` | Builds a chart from a query that already ran | No |
| `rebindWidgetQuery` | Points an existing chart at new data | No |
| `updateChartType` | Changes the chart type | No |
| `updateWidgetTitle` | Changes the chart title | No |
| `updateWidgetSorting` | Changes the sort order | No |
| `updateWidgetStyle` | Changes legend, labels and axis chrome | No |
| `updateWidgetDataOptions` | Changes series, bar, line and slice colors | No |
| `updateChartMeasureTypes` | Changes how each measure is rendered | No |
| `updateChartTrendForecast` | Adds or changes a trend line or forecast | No |

### Dashboards

| Tool | What it does | Writes |
| --- | --- | --- |
| `createDashboard` | Lays existing charts out as a dashboard | No |
| `loadDashboard` | Loads a dashboard that already exists | No |
| `addDashboardWidgets` | Adds charts to a dashboard | No |
| `removeDashboardWidgets` | Removes charts from a dashboard | No |
| `replaceDashboardWidgets` | Swaps charts on a dashboard | No |
| `updateDashboardTitle` | Changes the dashboard title | No |
| `updateDashboardRowHeight` | Changes a row's height tier | No |
| `addDashboardFilters` | Adds filters to a dashboard | No |
| `addDashboardNarration` | Adds an AI-written summary of what the data shows | No |

### Pulse workflows

| Tool | What it does | Writes |
| --- | --- | --- |
| `evaluatePulse` | Runs an existing Pulse workflow now and sends its notifications if the condition is met | **Sends notifications** |
| `listPulses` | Lists Pulse workflows | No |
| `getPulse` | Reads one Pulse workflow's definition | No |
| `listPulseNotifications` | Lists notifications a workflow has fired | No |
| `listPulseEvals` | Lists a workflow's evaluation history | No |
| `getPulseEval` | Reads one evaluation | No |
| `getPulseEvalResults` | Reads the per-query signals behind one evaluation | No |

## Security

Every request runs as the signed-in user. The server acts only within that user's Sisense permissions and never reaches another customer's tenant.

`evaluatePulse` is the only tool that is not read-only: it sends email, push and Slack notifications that cannot be unsent, and carries the MCP `destructiveHint` annotation. Creating or editing Pulse workflows is not available in this release.

## Docs

- Sisense MCP server: https://docs.sisense.com/main/SisenseLinux/mcp-server.htm
- Model Context Protocol: https://modelcontextprotocol.io

## License

MIT
