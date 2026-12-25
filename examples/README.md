# StudioMeyer CRM client examples

These examples use the hosted MCP endpoint `https://crm.studiomeyer.io/mcp`. Sign in through your client's OAuth flow and check the requested permissions.

## Connect

- Claude Code: `claude mcp add --transport http crm https://crm.studiomeyer.io/mcp`
- Cursor: merge the server entry from [cursor.json](cursor.json) into your `.cursor/mcp.json`.
- VS Code: merge the server entry from [vscode.json](vscode.json) into your `.vscode/mcp.json`.

Keep your existing server entries. The browser handles sign-in. See the [connector guide](../README.md#quick-start) for other clients.

## Discover tools before using them

On an initialized, authorized MCP session, a client can request the actual tool list and its input schemas with this JSON-RPC message.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

Use the returned schemas when preparing `tools/call` messages. The `crm_schema` tool describes CRM entities, required fields and supported values.

## Read-only examples for your assistant

> Use StudioMeyer CRM to summarize my open deals by stage. Keep all records unchanged.

The assistant can call `crm_get_pipeline` to read the pipeline.

> Which follow-ups are overdue? Show me the related companies and any deals that have no next step. Do not edit records.

The assistant can call `crm_attention` and read the related records using the available tools.

> Find the fictional company Test Company A and show me its contact history. If there are multiple matches, ask me which one I mean.

The assistant can call `crm_search` and `crm_get_timeline`. Use a test account containing sample records to try this workflow.

Clients with MCP Apps can display `crm_dashboard` in the chat. Other clients can use the tool's text or structured output.
