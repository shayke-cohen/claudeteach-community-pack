# MCP Servers — Extending AI Agents with the Model Context Protocol

<!-- hint:slides topic="MCP architecture, configuring servers, building custom servers" slides="4" -->

## What is MCP?

The Model Context Protocol (MCP) is an open standard that lets AI agents connect to external tools and data sources. Instead of baking every capability into the AI model itself, MCP lets you plug in servers that provide tools, data, and prompts on demand.

Think of MCP like USB for AI: a standardized way to connect any tool to any AI host.

## Architecture

MCP has three roles: Host (the AI application), Client (built into the host, manages connections), and Server (exposes tools, resources, prompts).

```mermaid
flowchart TB
    subgraph Host["Host (Claude Desktop, Cursor)"]
        Client["MCP Client"]
    end
    Server["MCP Server"]
    Tools["Tools"]
    Resources["Resources"]
    Prompts["Prompts"]

    Host <-->|stdio/SSE| Server
    Server --> Tools
    Server --> Resources
    Server --> Prompts
```

```mermaid
flowchart LR
    Host["Host\n(Claude Desktop, Cursor)"]
    Client["MCP Client\n(built into host)"]
    Server1["MCP Server\n(filesystem)"]
    Server2["MCP Server\n(database)"]
    Server3["MCP Server\n(custom)"]

    Host --- Client
    Client --- Server1
    Client --- Server2
    Client --- Server3
```

| Role | What It Does | Examples |
|------|-------------|---------|
| **Host** | The AI application the user interacts with | Claude Desktop, Cursor, Claude Code |
| **Client** | Built into the host; manages connections to servers | (internal — you don't build this) |
| **Server** | Exposes tools, resources, and prompts to the AI | Filesystem, GitHub, database, custom |

You build or install **servers**. The host and client are already provided by Claude Desktop, Cursor, etc.

## What Servers Provide

MCP servers can expose three types of capabilities:

### Tools

Functions the AI can call. Tools take parameters and return results.

```json
{
  "name": "search_files",
  "description": "Search for files matching a pattern",
  "inputSchema": {
    "type": "object",
    "properties": {
      "pattern": { "type": "string", "description": "Glob pattern" }
    },
    "required": ["pattern"]
  }
}
```

The AI decides when to call a tool based on the user's request and the tool's description.

### Resources

Read-only data the AI can access. Resources have URIs and return content.

```json
{
  "uri": "config://app-settings",
  "name": "Application Settings",
  "mimeType": "application/json"
}
```

Resources provide context without the AI needing to "do" anything — they're data, not actions.

### Prompts

Pre-written prompt templates the server offers. Users or the host can invoke them.

```json
{
  "name": "code-review",
  "description": "Review code for bugs and style issues",
  "arguments": [
    { "name": "code", "description": "The code to review", "required": true }
  ]
}
```

## Configuring MCP Servers

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or the equivalent on other platforms:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token"
      }
    }
  }
}
```

Each entry names a server, specifies how to launch it (`command` + `args`), and optionally provides environment variables.

### Cursor

Cursor supports MCP servers through its settings. Add servers in `.cursor/mcp.json` at the project root or in global settings:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["path/to/server.js"]
    }
  }
}
```

### Claude Code

Claude Code discovers MCP servers from `~/.claude/claude_desktop_config.json` or project-level `.claude/mcp.json`.

## Popular MCP Servers

| Server | What It Does |
|--------|-------------|
| `@modelcontextprotocol/server-filesystem` | Read/write files in a directory |
| `@modelcontextprotocol/server-github` | Search repos, read files, create PRs |
| `@modelcontextprotocol/server-postgres` | Query PostgreSQL databases |
| `@modelcontextprotocol/server-sqlite` | Query SQLite databases |
| `@modelcontextprotocol/server-brave-search` | Web search via Brave |
| `@modelcontextprotocol/server-fetch` | Fetch and parse web pages |

Find more at [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).

## Building Your Own MCP Server

### Node.js SDK

Install the SDK:

```bash
npm install @modelcontextprotocol/sdk
```

Minimal server with one tool:

```javascript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new McpServer({
  name: "my-server",
  version: "1.0.0",
});

server.tool("greet", { name: { type: "string" } }, async ({ name }) => ({
  content: [{ type: "text", text: `Hello, ${name}!` }],
}));

const transport = new StdioServerTransport();
await server.connect(transport);
```

### How It Works

1. The host launches your server as a child process
2. Communication happens over **stdio** (stdin/stdout) using JSON-RPC
3. The server advertises its tools, resources, and prompts
4. The AI calls tools when the user's request matches
5. The server executes the tool and returns results

### Transport

MCP uses two transports:

| Transport | How | Best For |
|-----------|-----|----------|
| **stdio** | stdin/stdout pipes | Local servers launched by the host |
| **SSE** | HTTP Server-Sent Events | Remote servers over the network |

Most servers use stdio — the host launches the server process and communicates via pipes.

## Debugging

### MCP Inspector

The official debugging tool:

```bash
npx @modelcontextprotocol/inspector
```

It launches a web UI where you can connect to any MCP server, browse its tools/resources, and call them interactively.

### Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Server not appearing | Config file typo | Check JSON syntax, verify paths |
| Tool calls fail | Missing environment variable | Add `env` to server config |
| Server crashes on start | Missing dependency | Run `npx` to auto-install, or `npm install` |
| Timeout errors | Server too slow to respond | Check for blocking operations |

## Security Considerations

- MCP servers run with your local user permissions — they can access anything you can
- Review server code before installing unknown servers
- Use environment variables for secrets (API keys, tokens) — don't hardcode them
- Limit filesystem servers to specific directories
- Network-facing servers (SSE) should use authentication

## Best Practices

1. **Start with official servers** — they're well-tested and maintained
2. **One server per concern** — keep servers focused (database server, file server, etc.)
3. **Write clear tool descriptions** — the AI uses them to decide when to call your tool
4. **Handle errors gracefully** — return informative error messages, don't crash
5. **Use the Inspector** — test your server before connecting it to Claude/Cursor
6. **Version your servers** — bumping the version helps hosts detect changes
