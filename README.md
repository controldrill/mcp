# ControlDrill MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for **ControlDrill**.

Published on the official MCP registry as `com.controldrill/mcp`.

## Connect

- **URL:** `https://mcp.controldrill.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 via WorkOS AuthKit (no API keys)

In any MCP client that supports remote servers + OAuth, add:

```json
{
  "mcpServers": {
    "controldrill": {
      "type": "http",
      "url": "https://mcp.controldrill.com/mcp"
    }
  }
}
```

The client discovers OAuth from the server metadata and opens a browser login. Paid plan required.

## Docs

- Product page: https://controldrill.com
- Official registry: search `com.controldrill/mcp` on [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)

## Note

This repository is the **public listing surface** (manifest + docs). The Worker implementation lives in the private monorepo; the live endpoint above is the source of truth.
