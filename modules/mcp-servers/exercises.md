# MCP Servers — Exercises

## Exercise 1: Configure Multiple Servers

**Task:** Install and configure at least two official MCP servers (e.g., filesystem + GitHub, or filesystem + Brave search). Verify both work by asking the AI questions that require each server.

**Validation:**
- [ ] Two MCP servers configured in the host config
- [ ] Both servers start successfully (check the host's MCP status)
- [ ] AI can use tools from server A (e.g., "list files in /tmp")
- [ ] AI can use tools from server B (e.g., "search GitHub for MCP examples")

**Hints:**
1. GitHub server needs a `GITHUB_TOKEN` in the `env` config
2. Use the Inspector to verify each server individually first
3. If a server fails to start, check the command path and required args

---

## Exercise 2: Build a Weather Tool

**Task:** Build an MCP server with a `get_weather` tool that takes a city name and returns mock weather data (no real API needed — return hardcoded data for 3-4 cities and "unknown" for others). Connect it to your AI host and ask about the weather.

**Validation:**
- [ ] Server has a `get_weather` tool with a `city` parameter
- [ ] Tool returns structured data (temperature, condition, humidity)
- [ ] Returns a clear message for unknown cities
- [ ] AI uses the tool when asked "What's the weather in Tokyo?"

**Hints:**
1. Start from the minimal server template in the content
2. Use a simple Map or switch statement for mock data
3. The tool description matters: "Get current weather for a city" helps the AI match

---

## Exercise 3: Add a Resource to an Existing Server

**Task:** Take your weather server (or any server) and add a resource that lists all supported cities. The resource should have a URI like `weather://supported-cities` and return a JSON array.

**Validation:**
- [ ] Resource is registered with a meaningful URI
- [ ] Resource returns data when fetched
- [ ] Inspector shows the resource in the resources tab
- [ ] AI can access the resource when asked "What cities do you support?"

**Hints:**
1. Use `server.resource()` similar to how you use `server.tool()`
2. Resources return content arrays just like tools
3. A good description helps the AI know when to fetch the resource

---

## Exercise 4: Error Handling and Input Validation

**Task:** Take any MCP server you've built and deliberately break it: pass invalid input (empty string, wrong type, extremely long input). Observe what happens. Then add input validation and clear error messages for each case.

**Validation:**
- [ ] Tested with at least 3 types of invalid input
- [ ] Server doesn't crash on any invalid input
- [ ] Each error case returns a descriptive error message
- [ ] The AI presents the error message helpfully to the user

**Hints:**
1. Try: empty string, null, a number instead of string, a 10MB string
2. Validate before processing: check type, length, and required fields
3. Return errors as text content, not exceptions: `{ content: [{ type: "text", text: "Error: city name required" }] }`

---

## Exercise 5: Multi-Tool Server

**Task:** Build an MCP server with at least 3 related tools (e.g., a note-taking server with `create_note`, `list_notes`, `search_notes`). Each tool should have clear descriptions and input schemas. Test the full workflow through the AI.

**Validation:**
- [ ] Server exposes 3+ tools
- [ ] Each tool has a descriptive name and description
- [ ] Input schemas define required parameters with descriptions
- [ ] AI can chain the tools naturally in conversation (create → list → search)
- [ ] All tools handle errors gracefully

**Hints:**
1. Store notes in memory (a Map or array) — no database needed
2. Each tool description should be distinct so the AI picks the right one
3. Test the complete workflow: "Create a note about MCP", then "List my notes", then "Search for MCP"
