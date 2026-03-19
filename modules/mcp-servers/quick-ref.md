# MCP Servers — Quick Reference

## Decision Tree: Which MCP Capability Should I Use?

| Need | Use | Example |
|------|-----|---------|
| AI performs an action (search, create, modify) | **Tool** | `search_files(pattern)`, `get_weather(city)` |
| AI needs read-only context/data | **Resource** | `config://app-settings`, `weather://supported-cities` |
| User triggers a pre-written interaction | **Prompt** | `code-review(code)` template |
| Server runs locally, launched by host | **stdio** transport | Default; no network exposure |
| Server runs remotely or needs HTTP | **SSE** transport | `url` in config instead of `command` |
| Debug without the AI | **MCP Inspector** | `npx @modelcontextprotocol/inspector` |
| AI never calls my tool | Improve **tool description** | Match wording to user intents |

## Architecture

```
Host (Claude Desktop / Cursor)
  └── Client (built-in)
        ├── Server A (filesystem)
        ├── Server B (github)
        └── Server C (your custom server)
```

## Server Capabilities

| Type | Purpose | Example |
|------|---------|---------|
| **Tool** | Callable function | `search_files(pattern)` |
| **Resource** | Read-only data | `config://app-settings` |
| **Prompt** | Template interaction | `code-review(code)` |

## Config Locations

| Host | Config File |
|------|------------|
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Cursor | `.cursor/mcp.json` (project) or global settings |
| Claude Code | `~/.claude/claude_desktop_config.json` or `.claude/mcp.json` |

## Config Format

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-name", "arg"],
      "env": { "API_KEY": "..." }
    }
  }
}
```

## Popular Official Servers

| Package | Purpose |
|---------|---------|
| `server-filesystem` | File read/write |
| `server-github` | GitHub repos and PRs |
| `server-postgres` | PostgreSQL queries |
| `server-sqlite` | SQLite queries |
| `server-brave-search` | Web search |
| `server-fetch` | Fetch web pages |

## Minimal Server (Node.js)

```javascript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new McpServer({ name: "my-server", version: "1.0.0" });
server.tool("my_tool", { param: { type: "string" } }, async ({ param }) => ({
  content: [{ type: "text", text: `Result: ${param}` }],
}));

await server.connect(new StdioServerTransport());
```

## Debugging

```bash
npx @modelcontextprotocol/inspector    # Launch Inspector UI
```

## Transports

| Transport | Communication | Use Case |
|-----------|--------------|----------|
| **stdio** | stdin/stdout pipes | Local servers (default) |
| **SSE** | HTTP Server-Sent Events | Remote/network servers |

## Troubleshooting

| Problem | Check |
|---------|-------|
| Server not appearing | Config JSON syntax, file path |
| Tool not called by AI | Tool description clarity |
| Server crashes | Missing deps, unhandled errors |
| Auth failures | `env` variables in config |
| Timeout on tool call | Blocking ops; use Inspector to isolate |
