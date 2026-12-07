# Portime MCP

[![Portime MCP connector](https://glama.ai/mcp/connectors/com.getportime/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.getportime/mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.getportime%2Fmcp-555)](https://registry.modelcontextprotocol.io/v0.1/servers/com.getportime%2Fmcp/versions/latest)
[![M8ven Score](https://m8ven.ai/badge/mcp/lake-dynamics-portime-mcp-ajevkg?v=248d8149754467304761d899e2f6f8b0)](https://m8ven.ai/mcp/lake-dynamics-portime-mcp-ajevkg?s=readme)

Official remote [Model Context Protocol](https://modelcontextprotocol.io/) server for [Portime](https://getportime.com). Connect Claude, Cursor, ChatGPT, or Grok with **OAuth 2.1 (PKCE + Dynamic Client Registration)** — no API key required — to track client time, manage tasks, run timers, and work with meeting recaps.

- **Endpoint (Streamable HTTP):** `https://app.getportime.com/api/mcp`
- **Docs:** [https://getportime.com/mcp](https://getportime.com/mcp)
- **Official MCP Registry:** [`com.getportime/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/com.getportime%2Fmcp/versions/latest) (v1.0.1)
- **Publisher:** Lake Dynamics / DLake Software

The Portime application itself is closed-source. This repository hosts the public MCP documentation and the `server.json` manifest used by the Official MCP Registry.

## Quick setup

Use the same Streamable HTTP URL in every client:

```json
{
  "mcpServers": {
    "portime": {
      "type": "streamable-http",
      "url": "https://app.getportime.com/api/mcp"
    }
  }
}
```

Then sign in with OAuth and pick the organization. You do not paste an API key.

### Cursor

Add a Streamable HTTP MCP server with `https://app.getportime.com/api/mcp`, or use the [Add to Cursor](https://getportime.com/mcp) install link on the docs page. Cursor completes OAuth 2.1 sign-in for you.

### Claude

Add Portime as a custom connector with the same URL, then complete the OAuth consent screen and choose the organization.

### ChatGPT

Add a custom MCP connector that points at `https://app.getportime.com/api/mcp` (Streamable HTTP) and complete OAuth sign-in.

### Grok Bot

Add Portime as a connected app / custom MCP connector with `https://app.getportime.com/api/mcp`, then sign in with OAuth and select the organization.

### Personal access token (optional)

Clients that do not use OAuth can send a Portime personal access token (created under **Account → Security → Personal access tokens**) as `Authorization: Bearer pt_…` or `x-api-key: pt_…`. OAuth 2.1 is the recommended path.

## Tools

The server exposes **31 tools** across these groups:

| Group | What you can do |
| --- | --- |
| **Clients & sub-clients** | List, create, move, and delete clients and sub-clients |
| **Projects** | List, create, and delete projects under a client |
| **Tasks** | List, create, and update tasks (including archive and unarchive); add comments |
| **Time entries** | Log, update, and delete hours (including duration and description adjustments); get time summaries |
| **Live timers** | Start, update (pause, resume, or discard), or stop timers (stopping saves a time entry) |
| **Recaps** | List and review meeting recaps, transcripts, and suggested actions |
| **Reports** | Generate custom PDF/Markdown client time reports |

An unauthenticated `tools/list` returns the public tool catalog. `initialize`, `tools/call`, and any request with an invalid or expired `Authorization` header require a valid OAuth access token or personal access token.

## Links

- [Portime](https://getportime.com)
- [MCP documentation](https://getportime.com/mcp)
- [Pricing](https://getportime.com/pricing)
- [Privacy](https://getportime.com/privacy)
- [Terms](https://getportime.com/terms)
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers/com.getportime%2Fmcp/versions/latest)
- [Glama connector](https://glama.ai/mcp/connectors/com.getportime/mcp)

## License

The contents of this documentation and manifest repository are licensed under the [MIT License](LICENSE). The Portime product and backend remain proprietary to Lake Dynamics / DLake Software.
