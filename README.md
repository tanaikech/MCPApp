# MCPApp

<a name="top"></a>
[![MIT License](http://img.shields.io/badge/license-MIT-blue.svg?style=flat)](LICENCE)

[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/tanaikech-mcpapp-badge.png)](https://mseep.ai/app/tanaikech-mcpapp)

---

### 🚀 **Special Announcement: Integrated with GASADK!**
**MCPApp** is now fully supported and can be used directly from [GASADK](https://github.com/tanaikech/adk-gas) (Google Apps Script Agent Development Kit). GASADK provides a comprehensive framework for building powerful multi-agent systems and utilizing MCP tools seamlessly in Google Apps Script. 

👉 **Check out [GASADK on GitHub](https://github.com/tanaikech/adk-gas) to boost your development!**

---

<a name="overview"></a>

# Overview

The **Model Context Protocol (MCP)** is an emerging standard designed to function as a universal adapter, enabling AI applications to seamlessly and securely connect with external systems and data sources. The core purpose of MCP is to provide a standardized method for AI models to request and receive contextually relevant information, which is crucial for performing complex tasks.

This repository introduces two directions:

1.  [An **MCP server** built with Google Apps Script for Gemini CLI and other MCP clients.](simpleMCPserver.md)
2.  [An **MCP network** built with Google Apps Script.](buildMCPNetwork.md)

# Sample curl commands for testing MCP server

## initialize

```json
curl -L "<YOUR_MCP_SERVER_URL>" -d '{"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"sample-mcp-client","version":"0.0.0"}},"jsonrpc":"2.0","id":0}'
```

## tools/list

```json
curl -L "<YOUR_MCP_SERVER_URL>" -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

## prompts/list

```json
curl -L "<YOUR_MCP_SERVER_URL>" -d '{"jsonrpc":"2.0","id":1,"method":"prompts/list","params":{}}'
```

## tools/call

```json
curl -L "<YOUR_MCP_SERVER_URL>" -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"<TOOL_NAME>","arguments":{<ARGUMENTS_FOR_TOOL>}}}'
```

---

## Dynamic Model & Thinking Routing (Gemini Decisions API)

`MCPApp` supports automatic model and `thinkingLevel` selection powered by the **Gemini Decisions API (`gemini-decision-1`, 0 output tokens)** across the 6-model pool (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-4-hydrogen`, `gemini-4-neon`, `gemini-4-argon`, `gemini-4-carbon`).

- **`modelRouting: "efficient"` (Default)**: Routes simple/standard tasks to low-cost fast models (`gemini-3.5-flash-lite` / `gemini-3.8-flash` / `gemini-4-hydrogen`) and automatically escalates to frontier models (`gemini-4-argon` / `gemini-4-carbon`) when complex reasoning or explicit maximum-capability directives are detected in the prompt.
- **`modelRouting: "quality"`**: Prioritizes maximum accuracy and deeper thinking over cost, with GAS 6-minute execution timeout guardrails.
- **`modelRouting: "fixed"`**: Bypasses the Decisions API completely and uses only the configured `model` and `generationConfig`.
- **Automatic Free-Tier Fallback (`billingTier: "auto"`)**: If a Paid-only model (`neon`/`argon`/`carbon`) returns HTTP 403/429, automatically falls back to `models/gemini-4-hydrogen`.
- **Per-Generation Logging & JSON Comparison**: Logs `[ModelRouting] role=... | mode=... | model=... | thinking=... | reason=...` on every generation call. Use `getModelRoutingConfig()` / `previewModelRouting(prompt)` to inspect/compare modes as JSON, and `GeminiDecisionsRouter.configureDefaults(...)` / `registerModels(...)` to customize for future Gemini models.

```javascript
const mcpApp = new MCPApp({
  model: "models/gemini-4-hydrogen",
  modelRouting: "efficient", // "efficient" (default) | "quality" | "fixed"
});
```

---
<a name="licence"></a>

# Licence

[MIT](LICENCE)

<a name="author"></a>

# Author

[Tanaike](https://tanaikech.github.io/about/)

[Donate](https://tanaikech.github.io/donate/)

<a name="updatehistory"></a>

# Update History

- v1.0.0 (May 8, 2025)
  1. Initial release.

- v1.0.1 (May 9, 2025)
  1. A bug in the logging was removed.

- v1.0.2 (May 29, 2025)
  1. From v1.0.2, in order to use MCPApp as a library, LockService is given.

- v2.0.0 (June 12, 2025)
  1. From v2.0.0, both the MCP client and the MCP server can be built by Google Apps Script.

- v2.0.1 (June 18, 2025)
  1. A bug was removed.

- v2.0.2 (June 19, 2025)
  1. A bug was removed.

- v2.0.3 (July 1, 2025)
  1. A bug was removed.

- v2.0.4 (July 2, 2025)
  1. A bug was removed.

- v2.0.5 (July 31, 2025)
  1. A bug was removed.

- v2.0.6 (August 1, 2025)
  1. "prompts/get" method was updated.

- v2.0.7 (August 6, 2025)
  1. Starting with v2.0.7, you can now selectively enable or disable the **LockService**.
  - By default, this library runs with the LockService enabled. To disable it, simply modify `return new MCPApp.mcpApp({ accessKey: "sample" })` to `return new MCPApp.mcpApp({ accessKey: "sample", lock: false })`.
  - When the LockService is disabled (`lock: false`), asynchronous requests from clients like the Gemini CLI may see an increase in processing speed. However, it's important to note that the maximum number of concurrent requests must not exceed 30. Please use this option with caution.

- v2.0.8 (August 6, 2025)
  1. A bug was removed.

- v2.0.10 (May 9, 2026)
  1. Refactored MCPApp.

- v2.0.11 (May 9, 2026)
  1. A bug was removed.

- v2.1.0 (May 10, 2026)
  1. A bug was removed.

- v2.1.1 (May 12, 2026)
  1. A bug was removed.

- v2.1.2 (May 12, 2026)
  1. Modified

- v2.1.7 (May 15, 2026)
  1. Several bugs were removed.

- v2.2.0 (May 19, 2026)
  1. `const mcpServers = ["mcp-url-1", { "mcp-server-name": { "httpUrl": "https://mcp-url-2", "headers": { "key": "value" } } }]` can be used for using MCP servers.

- v2.3.0 (June 10, 2026)
  1. Added multi-channel sheet logging. When a spreadsheet ID is specified, logs are stored in the "MCP" sheet; otherwise, the "log" sheet is used. Headers `["Date", "Method", "ID", "Direction", "Message"]` are automatically created with formatting, and sheets are initialized thread-safely under LockService lock.
  2. Enhanced error messaging by prefixing with `[MCP Server Error]` or `[MCP Client Error]` to simplify debugging.

- v2.4.0 (June 24, 2026)
  1. Upgraded default model to `models/gemini-3.1-flash-lite`.
  2. Integrated `GasHookManager` compatibility to support BeforeTool and AfterTool hooks on the MCP server side.

- v2.5.0 (November 27, 2026)
  1. Upgraded default model to `models/gemini-4-hydrogen` with Streamable HTTP / SSE MCP transport, `Mcp-Session-Id`, `MCP-Protocol-Version`, pagination (`nextCursor`), and Google Workspace MCP GA compatibility.
  2. Integrated `modelRouting` (`"efficient"` default / `"quality"` / `"fixed"`) across MCP Orchestrator, Step Executor, and Summarizer calls with per-generation `[ModelRouting]` logging and token telemetry.

[TOP](#top)
