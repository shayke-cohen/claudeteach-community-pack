# MCP Servers — Quiz

## Question 1

<!-- VISUAL: drag-order -->

What are the three roles in the MCP architecture?

A) Client, Server, Database
B) Host, Client, Server
C) Browser, API, Backend
D) Agent, Tool, Resource

<!-- ANSWER: B -->
<!-- EXPLANATION: MCP defines three roles: Host (the AI application like Claude Desktop), Client (built into the host, manages connections), and Server (provides tools/resources). It's not about databases (A), web architecture (C), or just the capability types (D). -->

## Question 2

What are the three types of capabilities an MCP server can expose?

A) Routes, Middleware, Controllers
B) Queries, Mutations, Subscriptions
C) Tools, Resources, Prompts
D) Read, Write, Execute

<!-- ANSWER: C -->
<!-- EXPLANATION: MCP servers expose Tools (callable functions), Resources (read-only data with URIs), and Prompts (template interactions). The other options describe web frameworks (A), GraphQL (B), or file permissions (D). -->

## Question 3

How does a typical MCP server communicate with the host application?

A) HTTP REST API
B) GraphQL over WebSocket
C) stdio (stdin/stdout) using JSON-RPC
D) gRPC with Protocol Buffers

<!-- ANSWER: C -->
<!-- EXPLANATION: The default MCP transport is stdio — the host launches the server as a child process and communicates via stdin/stdout using JSON-RPC messages. SSE (HTTP) is available as an alternative for remote servers, but stdio is the standard. Not REST (A), GraphQL (B), or gRPC (D). -->

## Question 4

You add a new MCP server but the AI never calls its tools. What is the most likely cause?

A) The server needs more RAM
B) The tool description doesn't match the user's intent
C) MCP only works with Claude, not other hosts
D) You need to call the tool manually first to activate it

<!-- ANSWER: B -->
<!-- EXPLANATION: The AI reads tool descriptions to decide when to call them. A vague or mismatched description means the AI won't recognize when the tool is relevant. It's not about RAM (A), MCP works with multiple hosts (C), and tools don't need manual activation (D). -->

## Question 5

What tool should you use to debug an MCP server independently from the AI host?

A) Chrome DevTools
B) MCP Inspector
C) Postman
D) The server's log file

<!-- ANSWER: B -->
<!-- EXPLANATION: The MCP Inspector (`npx @modelcontextprotocol/inspector`) is the official debugging tool — it connects to any MCP server and lets you browse tools, call them, and inspect responses. Chrome DevTools (A) is for web pages. Postman (C) is for HTTP APIs. Server logs (D) help but don't let you interactively test tools. -->

## Question 6

<!-- VISUAL: matching -->

What is the key difference between an MCP Tool and an MCP Resource?

A) Tools are faster, Resources are slower
B) Tools perform actions with parameters, Resources provide read-only data
C) Tools are written in JavaScript, Resources are JSON files
D) Tools require authentication, Resources are public

<!-- ANSWER: B -->
<!-- EXPLANATION: Tools are callable functions that take parameters and perform actions (search, create, modify). Resources are read-only data identified by URIs that provide context. The distinction is action vs. data, not speed (A), language (C), or authentication (D). -->

## Question 7

Why is stdio the default transport for MCP instead of HTTP?

A) stdio is faster than HTTP
B) stdio requires no network exposure, keeping the server local and secure
C) HTTP doesn't support JSON
D) stdio works on more operating systems

<!-- ANSWER: B -->
<!-- EXPLANATION: stdio keeps the server as a local child process with no network surface area. This is more secure than exposing an HTTP endpoint. While stdio can be faster (A), security is the primary reason. HTTP supports JSON fine (C), and both work cross-platform (D). -->

## Question 8

<!-- VISUAL: matching -->

Match MCP capability to description. Which description correctly matches "Resource"?

A) Callable function the AI invokes when user intent matches
B) Read-only data with URI that provides context
C) Pre-written template the user or host invokes
D) Transport layer for stdio or SSE communication

<!-- ANSWER: B -->
<!-- EXPLANATION: Resources are read-only data identified by URIs (e.g., config://app-settings). Tools (A) are callable. Prompts (C) are templates. Transport (D) refers to stdio/SSE, not a capability type. -->
