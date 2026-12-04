---
name: dashboards
description: Create or edit Langfuse dashboards, charts, formulas, and Markdown widgets through the project MCP server.
---

# Dashboard authoring

Fetch the [MCP setup docs](https://langfuse.com/docs/api-and-data-platform/features/mcp-server) and [dashboard docs](https://langfuse.com/docs/metrics/features/custom-dashboards) for connection and product context. The REST-backed CLI and MCP widget write contracts differ; do not translate a new widget into a classic REST body.

1. Discover the connected project's MCP tools and input schemas, then call `getDashboardWidgetGuide` before authoring. Its returned schema, workflow, and examples describe the installed server's widget contract. If the guide or required tools are missing, explain the capability gap; do not silently substitute classic widgets or assume a Cloud feature exists on an older self-hosted server.
2. Use the guide's chart and Markdown examples for complete definitions. Before updating, read the widget and pass its current revision as `expectedRevision`, following the discovered save/update schema. Keep schema version and saved-widget revision separate. Use the guide's managed-dashboard copy or legacy-placement conversion workflow when applicable; neither is an ordinary widget update.
3. For comparisons that cannot use a supported breakdown, inspect the guide's `costPerObservationByTenant` example: separately filtered inputs feed named formulas, with only the formulas visible. Discover actual population values first. Adapt its denominator to the question; cost per observation does not mean cost per run. Follow the live guide's query/formula limits and backend restrictions; hidden queries still execute, so this is a bounded comparison, not a way to enumerate every user or category.
4. Follow the guide's query validation, rendering, save/readback, and date-range workflow using only tools actually exposed by the connection. In particular, keep a big-number chart to one visible ungrouped result, with calculation inputs hidden. Report a failed save as a failure, not a completed dashboard.
