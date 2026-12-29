# Installing RankInPublic MCP Server (Zero Auth)

RankInPublic runs a hosted, zero-authentication Streamable HTTP MCP server at:

`https://rankinpublic.xyz/api/mcp`

No API key, account, or local build step is required.

## Cline / Roo Code / Cursor / Claude Code Configuration

Add this entry to your MCP settings (`mcpServers`):

```json
{
  "mcpServers": {
    "rankinpublic": {
      "type": "streamable-http",
      "url": "https://rankinpublic.xyz/api/mcp"
    }
  }
}
```

## Available Tools

- `get_submission_guide` — fetch current tags, badge HTML, and submission rules
- `submit_product` — submit a SaaS, AI tool, or startup and get a permanent URL immediately
- `verify_badge` — upgrade a listing to a permanent DR 55 dofollow backlink via homepage badge or social post

## Verification

Confirm the server is reachable:

```bash
curl -s https://rankinpublic.xyz/api/mcp
```
