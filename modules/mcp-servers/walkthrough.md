# MCP Servers Walkthrough — Learn by Doing

## Introduction

<!-- hint:video youtube="kQq4VwEB2Mk" -->
<!-- hint:slides topic="What is MCP and why it matters for AI agents" slides="3" -->

**Overview:** The Model Context Protocol (MCP) lets you extend AI agents like Claude and Cursor with tools and resources. You configure servers, the host launches them, and the AI uses them transparently. This walkthrough covers architecture, configuration, and building your own MCP server.

**What you'll learn:**
- The three MCP roles: Host, Client, Server
- Installing and configuring MCP servers in Claude Desktop and Cursor
- Using the MCP Inspector to debug tools
- Building a minimal server with tools and resources
- Security and best practices for MCP servers

**Resources for later:**
- MCP Official Specification — https://modelcontextprotocol.io/
- MCP GitHub Organization — https://github.com/modelcontextprotocol

---

## Before We Begin

Have you ever wanted an AI assistant to read your project files, call an API, or access a database? MCP makes that possible by exposing capabilities as tools and resources.

**Question:** What capability would you most want to add to your AI assistant? A file browser, a calculator, an API client, or something else? Why?

---

## Step 1: Understand the Architecture

**Embed:** https://modelcontextprotocol.io/

<!-- hint:diagram mermaid-type="flowchart" topic="MCP architecture: host, client, server" -->
<!-- hint:card topic="MCP roles: Host, Client, Server" -->

**Task:** Draw (on paper or in a text file) the three MCP roles: Host, Client, Server. Label which role Claude Desktop plays, which role you build, and where tools/resources/prompts live. Use the filesystem server as a concrete example.

**Question:** Why is the server a separate process from the host? What would happen if the filesystem tool was built directly into Claude Desktop instead?

**Checkpoint:** The user can diagram the three roles and understands separation of concerns — MCP servers are modular, swappable, and can be developed independently from the host application.

---

## Step 2: Install and Configure a Server

<!-- hint:buttons topic="Config options: command, args, env" -->

**Task:** Install the official filesystem MCP server. Add it to your Claude Desktop (or Cursor) configuration pointing at a specific directory. Restart the application and verify the server appears.

For Claude Desktop, edit the config JSON:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp/mcp-test"]
    }
  }
}
```

**Question:** The config specifies a command (`npx`) and args. What does this tell you about how the host launches servers? Why not just point to a URL?

**Checkpoint:** The user has a working MCP server configured and understands the host launches it as a child process communicating via stdio.

---

## Step 3: Use the Server Through the AI

**Task:** Create a few files in the directory your filesystem server can access. Then ask the AI: "What files are in my directory?" or "Read the contents of test.txt." Watch the tool calls — the AI uses the filesystem server's tools.

**Question:** The AI chose to call the filesystem tool. How did it know this tool existed and when to use it? What role does the tool's `description` field play?

**Checkpoint:** The user sees the AI calling MCP tools transparently. They understand the AI reads tool descriptions to decide which tools match the user's intent.

---

## Step 4: Explore the MCP Inspector

**Task:** Launch the MCP Inspector with `npx @modelcontextprotocol/inspector`. Connect it to the filesystem server. Browse the tools it exposes — list them, read their schemas, and call one manually.

**Question:** You just called a tool directly without an AI. Why is this useful for debugging? What would you check here if the AI wasn't calling your tool correctly?

**Checkpoint:** The user has used the Inspector to browse and test tools. They understand it's the primary debugging tool — it lets you verify tool schemas and behavior independently from the AI.

---

## Step 5: Build a Minimal Server

**Task:** Create a new Node.js project and build a minimal MCP server with one tool. The tool can do anything simple — return the current date, count words in a string, or generate a random number. Use the `@modelcontextprotocol/sdk` package.

```bash
mkdir my-mcp-server && cd my-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk
```

**Question:** Your server communicates via stdio (stdin/stdout). Why is stdio the default transport? What are the trade-offs compared to HTTP?

**Checkpoint:** The user has a working minimal MCP server. They understand stdio is simple and secure (no network exposure), while HTTP/SSE enables remote servers.

---

## Step 6: Connect Your Server to the AI

<!-- hint:terminal -->

**Task:** Add your custom server to the Claude Desktop or Cursor config (pointing `command` to `node` and `args` to your server file). Restart and ask the AI a question that should trigger your custom tool. Does it work?

**Question:** If the AI didn't call your tool, what's the first thing you'd check? How does the tool's description affect whether the AI picks it?

**Checkpoint:** The user has their custom server connected and the AI calling its tool. If it didn't work on the first try, they debugged using the Inspector and improved the tool description.

---

## Step 7: Add Resources

**Task:** Extend your server to expose a resource (read-only data). For example, a resource that returns your app's configuration or a status summary. Resources use URIs like `config://my-app`.

**Question:** What's the difference between a tool and a resource? When would you use a resource instead of a tool? Can the AI call a resource on its own, or does it need to be prompted?

**Checkpoint:** The user has implemented a resource and understands tools are for actions (with parameters), while resources are for providing context (read-only data).

---

## Step 8: Security and Best Practices

<!-- hint:celebrate -->

**Task:** Review your server's code. List every side effect it can perform (file reads, writes, network calls, env var access). Then add one safety measure: restrict a file path, validate an input, or add an error handler that returns a clear message instead of crashing.

**Question:** MCP servers run with your user permissions. What could a malicious server do? How would you evaluate a third-party server before installing it?

**Checkpoint:** The user has audited their server and added at least one safety measure. They understand MCP servers are trusted code running locally and should be reviewed before installation.
