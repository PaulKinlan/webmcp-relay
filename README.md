# webmcp-relay

`webmcp-relay` is a STDIO MCP server (Node.js `>=22.5`) that relays a web page's WebMCP tools to AI agents through [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), while indexing discovered tools in a local SQLite FTS5 registry for cross-site lookup.

It starts Chrome DevTools MCP with `--category-experimental-webmcp`, launches or attaches to Chrome, navigates on demand with `open_page`, discovers page WebMCP tools, exposes them as dynamic or stable MCP tools alongside `chrome_*` browser controls, and logs local discovery, execution, and eval telemetry.

## Critical Caveats & Requirements

> [!IMPORTANT]
> - **Chrome Canary & WebMCP feature flags required:** Launching Chrome forwards `--enable-features=WebMCPTesting,DevToolsWebMCPSupport` and defaults harnesses to `--channel canary`. On verified local runs, default Chrome 148 lists tools but fails execution with `Protocol error (WebMCP.invokeTool): 'WebMCP.invokeTool' wasn't found`; Chrome Canary 150 supports both listing and execution.
> - **Attaching via `--devtools-url`:** When attaching to an existing Chrome instance, `webmcp-relay` does **not** launch Chrome and cannot inject `--channel`, `--headless`, or feature flags—start Chrome yourself with `--enable-features=WebMCPTesting,DevToolsWebMCPSupport` and a dedicated `--user-data-dir`.
> - **Do not use `npm run` in MCP client configs:** `npm` can write script banners to `stdout` and corrupt STDIO MCP framing. Configure clients to run `npx` or `node` directly.
> - **Not a crawler:** The local SQLite registry and telemetry stay local by default and only contain tools from pages the relay has opened, refreshed, or seeded through evals.
> - **Dynamic DevTools dependency:** `chrome-devtools-mcp` is spawned as a command (not a peer dependency); pin a version with `--mcp-package` if needed.

## Quick Start

Install dependencies for local development (or run directly via `npx` once published):

```sh
npm install
```

Configure your MCP client (`mcpServers`):

```json
{
  "mcpServers": {
    "webmcp-relay": {
      "command": "npx",
      "args": [
        "-y",
        "webmcp-relay",
        "--headless",
        "--channel",
        "canary"
      ]
    }
  }
}
```

For local development from a checked-out repo (avoid `npm run` in client configs):

```json
{
  "mcpServers": {
    "webmcp-relay": {
      "command": "node",
      "args": [
        "/path/to/webmcp-relay/src/webmcp-relay.js",
        "--headless",
        "--channel",
        "canary"
      ]
    }
  }
}
```

Run from the terminal, use stable fallback mode, or attach to a running Chrome Canary session:

```sh
# Dynamic mode (default): exposes open_page, registry tools, chrome_*, and webmcp_tool_*
npm run relay -- --headless --channel canary

# Stable mode: fixed tool list (webmcp_list_tools / webmcp_call_tool) without list_changed
npm run relay:stable -- --headless --channel canary

# Attach to an existing Chrome Canary started with --remote-debugging-port=9222
npx -y webmcp-relay --devtools-url http://127.0.0.1:9222
```

To start Chrome Canary manually for `--devtools-url` debugging (note `--devtools-url` is the Chrome DevTools endpoint, not the website URL):

```sh
/Applications/Google\ Chrome\ Canary.app/Contents/MacOS/Google\ Chrome\ Canary \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/webmcp-chrome \
  --enable-features=WebMCPTesting,DevToolsWebMCPSupport
curl http://127.0.0.1:9222/json/version
```

For agents that support skills, the npm package ships [`SKILL.md`](SKILL.md) so the model calls `open_page` on ordinary navigation requests without requiring the user to mention WebMCP, MCP, or relay tools.

## Architecture

```mermaid
flowchart LR
    Agent["MCP Client or Agent (Codex, Claude, Gemini)"] -->|"STDIO MCP: open_page and tool calls"| Relay["webmcp-relay (STDIO MCP Server)"]
    Relay -->|"STDIO MCP: experimental WebMCP bridge"| DevTools["Chrome DevTools MCP (chrome-devtools-mcp)"]
    DevTools -->|"CDP with WebMCPTesting flags"| Chrome["Chrome Canary (Target Web Page)"]
    Relay -->|"Persist and FTS5/BM25 search"| Registry["Local Tool Registry (registry.sqlite)"]
    Relay -->|"Record local events"| Telemetry["Local Telemetry (telemetry.sqlite)"]
```

1. **Active page discovery:** Calling `open_page` navigates Chrome, runs `list_webmcp_tools`, updates the exposed MCP tools (`webmcp_tool_*`), and emits `notifications/tools/list_changed` in dynamic mode.
2. **Global registry discovery:** Every discovered tool is stored locally with its URL, origin, name, title, description, and input schema. `webmcp_search_registry` searches across previously discovered sites via SQLite FTS5/BM25, and `webmcp_execute_registry_tool` re-opens the saved URL, refreshes live tools, verifies the tool still exists, and executes it.

## Core Capabilities & MCP Tools

| Tool / Feature | Mode | Purpose |
| --- | --- | --- |
| `open_page` (`webmcp_open_site`) | Both | Navigate Chrome to a URL, discover page WebMCP tools, and refresh the registry |
| `webmcp_refresh_tools` | Both | Re-scan the active page's WebMCP tools after page state changes |
| `webmcp_list_tools` / `webmcp_call_tool` | Both | Stable fallback tools to inspect and invoke active page tools by original name |
| `webmcp_search_registry` | Both | Search previously discovered tools globally via SQLite FTS5/BM25 |
| `webmcp_execute_registry_tool` | Both | Re-open a registry result's saved URL, verify the tool exists, and execute it |
| `webmcp_tool_*` (e.g. `webmcp_tool_query`) | Dynamic | Dynamically exposed active page WebMCP tools updated via `tools/list_changed` |
| `chrome_*` (e.g. `chrome_list_pages`) | Dynamic | Proxied Chrome DevTools MCP browser/page tools (raw WebMCP tools hidden) |

- **Local SQLite registry & telemetry:** Tracks `useCount` and `lastUsed`, provides CLI inspection (`webmcp-relay registry stats|list|search|show`), writes JSON-line logs to `stderr` or `--log-file`, and supports `--registry-db` / `--no-registry` and `--telemetry-db` / `--no-telemetry`.
- **Multi-tier eval & harness suite:** Supports deterministic browser evals (`eval run`), offline FTS5 search-quality evals (`eval search`), LLM-in-the-loop evals (`eval agent`), external CLI harnesses (`eval harness` for Codex, Claude Code, Gemini CLI), and direct DevTools smoke tests (`smoke:devtools`).

### Key Relay Flags

| Flag | Purpose |
| --- | --- |
| `--dynamic` / `--stable` | Expose dynamic `webmcp_tool_*` + `chrome_*` (default) or fixed fallback wrapper tools |
| `--headless` / `--channel <name>` | Launch Chrome headlessly or pick a Chrome release channel (e.g. `canary`) |
| `--devtools-url <url>` | Attach to an existing Chrome DevTools endpoint instead of launching Chrome (`--browser-url` alias) |
| `--mcp-package <pkg>` | Pin the `chrome-devtools-mcp` package version spawned via `npx` |
| `--registry-db <path>` / `--no-registry` | Override or disable local SQLite FTS5 registry persistence and lookup tools |
| `--telemetry-db <path>` / `--no-telemetry` | Override or disable local SQLite telemetry logging |
| `--log-level <level>` / `--log-file <path>` | Control JSON-line `stderr`/file logs (`off`, `error`, `warn`, `info`, `debug`); `--verbose` adds DevTools `stderr` |

See the [full CLI options reference](docs/configuration-and-modes.md#relay-cli-options-reference) for `--url`, `--timeout`, `--chrome-features`, `--server-arg`, and environment variables.

## Documentation Index

| Guide | Covers |
| --- | --- |
| [Agent Skill (`SKILL.md`)](SKILL.md) | Packaged prompt rules for `open_page`, `webmcp_tool_*`, `chrome_*`, and registry workflows |
| [Configuration, Modes & Chrome Setup](docs/configuration-and-modes.md) | Dynamic vs. stable modes, discovery model, MCP client JSON, `--devtools-url` attach guide, CLI flags |
| [Local Tool Registry](docs/local-registry.md) | SQLite FTS5/BM25 ranking, discovery/use lifecycle, DB paths, `registry` CLI inspection commands |
| [Telemetry & Relay Logging](docs/telemetry-and-logging.md) | Local SQLite telemetry event types, JSONL `stderr`/`--log-file` logging, levels, env vars, event reference |
| [Evals & Agent Harnesses](docs/evals-and-harnesses.md) | Deterministic, search-quality, LLM-in-the-loop, and Codex/Claude/Gemini harness evals, case shapes, scoring |
| [Commands, Chrome Notes & Verification](docs/commands-and-verification.md) | Local command cookbook, `smoke:devtools`, Chrome 148 vs. Canary 150 compatibility, local verification notes |

## Common Commands & Testing

```sh
# Pure unit tests (uses fake bridges; does NOT require or launch Chrome)
npm test

# Offline registry search-quality eval (no Chrome or LLM required)
npm run eval:search -- evals/search/registry-search-quality.json --report ./reports/search-quality.json

# Inspect local SQLite registry
node ./src/webmcp-relay.js registry stats

# Run bundled browser evals or Codex agent harness (always pass npm's -- separator before flags)
npm run eval:all -- --headless --channel canary
npm run eval:harness:codex -- evals/agent/pizza-maker.json
```
