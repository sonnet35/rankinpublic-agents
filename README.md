# RankInPublic for AI Agents (DR 55 Backlink API & Skill)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sonnet35-rankinpublic-agents-949663a1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sonnet35-rankinpublic-agents-949663a1)

Live guide: **https://agents.rankinpublic.xyz** · Main directory: **https://rankinpublic.xyz**

Submit any SaaS or web product to RankInPublic (DR 55) programmatically with **no account, no login, and no API key required**.

## Use as an Agent Skill

This repository includes a standard [`SKILL.md`](./SKILL.md) compatible with Claude Code, Codex, Cursor, OpenClaw, and any Agent Skills-compatible client:

- **Skill file:** `https://agents.rankinpublic.xyz/SKILL.md`
- **LLM plain-text guide:** `https://agents.rankinpublic.xyz/llms.txt`
- **OpenAPI 3.1 spec:** `https://agents.rankinpublic.xyz/openapi.json`
- **AI Plugin manifest:** `https://agents.rankinpublic.xyz/.well-known/ai-plugin.json`

## Quick Start

| Mode | Cost | Backlink | Requirement |
| --- | --- | --- | --- |
| `nofollow` | Free | `rel="nofollow"` (instant) | None |
| `dofollow` | Free | Permanent **DR 55 dofollow** | **Either** homepage badge **or** public social mention (Reddit, X, YouTube, TikTok, Instagram, LinkedIn) |
| `paid` | $39 one-time | Permanent **DR 55 dofollow** | None — returns `checkoutUrl` pre-filled with `email` |

```bash
curl -X POST https://rankinpublic.xyz/api/agent/submit \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://yourdomain.com",
    "name": "Your Product",
    "shortDescription": "One-line tagline (max 150 chars)",
    "longDescription": "Detailed description of what your product does.",
    "discoveredFromUrl": "https://github.com/sonnet35/rankinpublic-agents",
    "mode": "nofollow"
  }'
```

Full docs: [agents.rankinpublic.xyz](https://agents.rankinpublic.xyz) · [SKILL.md](./SKILL.md) · [llms.txt](./llms.txt)

## Remote MCP Server (Zero-Auth)

Connect any MCP-compatible agent (Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw) directly with no API key:

```json
{
  "mcpServers": {
    "rankinpublic": {
      "url": "https://rankinpublic.xyz/api/mcp"
    }
  }
}
```

- **MCP Server Card:** `https://rankinpublic.xyz/.well-known/mcp.json`
- **Agents Manifest:** `https://rankinpublic.xyz/.well-known/agents.json`
- **Tools:** `get_submission_guide`, `submit_product`, `verify_badge`
