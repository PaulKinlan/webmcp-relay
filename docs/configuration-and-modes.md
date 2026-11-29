# Configuration, Modes & Chrome Setup

[Back to README](../README.md) · [Agent Skill](../SKILL.md)

## Discovery Model

Discovery happens at two levels: the active page and the local registry.

### Active Page Discovery

1. The agent calls `open_page` with a URL.
2. `webmcp-relay` navigates Chrome through Chrome DevTools MCP.
3. The relay calls Chrome DevTools MCP `list_webmcp_tools` for the page.
4. The relay exposes the current page tools to the MCP client.
5. In dynamic mode, the relay sends `notifications/tools/list_changed` so clients can refresh and see tools such as `webmcp_tool_query`.

### Registry Discovery

1. Every discovered page tool is stored locally with its site URL, origin, name, title, description, and input schema.
2. Re-discovering a page updates existing registry entries, including last-seen time and current metadata.
3. Tool calls update usage fields such as `useCount` and `lastUsed`.
4. `webmcp_search_registry` searches across all previously discovered tools, not only tools on the active page.
5. `webmcp_execute_registry_tool` opens the stored site URL, refreshes the live WebMCP tools, verifies the selected tool still exists, and executes it.

> [!NOTE]
> This is not a crawler. The registry only contains tools from pages the relay has opened, refreshed, or seeded through evals, and stays local by default.

## Relay Modes (`--dynamic` vs. `--stable`)

By default, `webmcp-relay` runs in **dynamic mode** (`--dynamic` or `--mode dynamic`).

Dynamic mode exposes wrapper tools first:

- `open_page`
- `webmcp_open_site` (compatibility alias for `open_page`)
- `webmcp_refresh_tools`
- `webmcp_list_tools`
- `webmcp_call_tool`
- `webmcp_search_registry` (when registry is enabled)
- `webmcp_execute_registry_tool` (when registry is enabled)

After `open_page`, the relay calls Chrome DevTools MCP `list_webmcp_tools`, rebuilds its MCP tool list, and sends `notifications/tools/list_changed`. Clients that refresh tools will then see page tools such as `webmcp_tool_query` (`webmcp_tool_*`).

Dynamic mode also re-exposes non-WebMCP Chrome DevTools MCP tools with a `chrome_` prefix after Chrome DevTools MCP has connected. This lets the agent use browser and page controls such as `chrome_close_page`, `chrome_list_pages`, selecting tabs, waiting, screenshots, clicking, typing, or other interaction tools supported by the installed Chrome DevTools MCP server. The raw `list_webmcp_tools` and `execute_webmcp_tool` tools are hidden because the relay already provides WebMCP-specific wrappers.

**Stable mode** is available for MCP clients that do not support dynamic tool-list refresh:

```sh
npx -y webmcp-relay --stable
```

Or locally:

```sh
npm run relay:stable -- --headless --channel canary
```

In stable mode, use `webmcp_list_tools` to inspect current page tools and `webmcp_call_tool` to invoke a tool by its original WebMCP name.

## MCP Client Config & `SKILL.md`

Once published, the intended MCP client setup is:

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

For local development from this repository:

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

> [!WARNING]
> Do not use `npm run` in MCP client config because `npm` can write script banners to `stdout` and break STDIO MCP framing.

### Packaged Agent Skill (`SKILL.md`)

The npm package also ships [`../SKILL.md`](../SKILL.md) for agents that can load skills. It instructs the model to:

- Call `open_page` for normal requests to open, visit, browse, go to, load, inspect, or navigate to a URL without requiring the user to say "WebMCP", "MCP", "relay", or "tools" (with `webmcp_open_site` only as a compatibility alias).
- Prefer dynamically exposed `webmcp_tool_*` tools after `open_page`, falling back to `webmcp_list_tools` / `webmcp_call_tool` when dynamic refresh is unavailable, and calling `webmcp_refresh_tools` when page state changes.
- Use `chrome_*` tools for browser and page interactions outside WebMCP (tabs, clicking, typing, waiting, screenshots, inspection).
- Use `webmcp_search_registry` when a task might match a previously discovered tool, then `webmcp_execute_registry_tool` with the chosen registry result ID.

## Attach To Existing Chrome

By default, `webmcp-relay` asks Chrome DevTools MCP to launch Chrome for you. For debugging, you can attach to a Chrome instance that you start yourself using `--devtools-url`.

`--devtools-url` is the Chrome DevTools endpoint of an already-running Chrome process—it is **not** the website URL to open. The page URL is still passed later to the `open_page` MCP tool (or `--url` at startup).

1. Start Chrome Canary with a DevTools port and the WebMCP feature flags:

   ```sh
   /Applications/Google\ Chrome\ Canary.app/Contents/MacOS/Google\ Chrome\ Canary \
     --remote-debugging-port=9222 \
     --user-data-dir=/tmp/webmcp-chrome \
     --enable-features=WebMCPTesting,DevToolsWebMCPSupport
   ```

2. Check that the DevTools endpoint is reachable:

   ```sh
   curl http://127.0.0.1:9222/json/version
   ```

3. Attach the relay or harness to that Chrome instance:

   ```sh
   npx -y webmcp-relay --devtools-url http://127.0.0.1:9222
   ```

   ```sh
   npm run eval:harness:codex -- evals/agent/pizza-maker.json \
     --devtools-url http://127.0.0.1:9222 \
     --log-level debug
   ```

> [!IMPORTANT]
> When `--devtools-url` is used, `webmcp-relay` does not launch Chrome, so it cannot add `--channel`, `--headless`, or WebMCP feature flags for you. Start Chrome yourself with `--enable-features=WebMCPTesting,DevToolsWebMCPSupport`, and use a separate `--user-data-dir` so Chrome does not reuse an existing profile and ignore launch flags.

`--browser-url` is kept as a backwards-compatible alias for `--devtools-url`, though `--devtools-url` is clearer and preferred.

## Chrome DevTools MCP & Feature Flag Behavior

- Chrome DevTools MCP is spawned as a command (`npx -y chrome-devtools-mcp@latest --category-experimental-webmcp ...`); it is **not** a peer dependency. Use `--mcp-package` to pin a specific version if needed.
- Whenever `webmcp-relay` launches Chrome, it always forwards `--enable-features=WebMCPTesting,DevToolsWebMCPSupport` via `--chrome-arg`. Additional features passed via `--chrome-features` are merged with these required flags.
- See [Commands, Chrome Notes & Verification](commands-and-verification.md#chrome-version-note) for Chrome 148 vs. Chrome Canary 150 behavior.

## Relay CLI Options Reference

| Flag | Description |
| --- | --- |
| `--dynamic` / `--stable` / `--mode <mode>` | Relay mode (`dynamic` is default; `stable` keeps a fixed tool list) |
| `--url <url>` | Optional initial page URL to open before connecting STDIO |
| `--wait-for-text <text>` | Wait for text on the initial page before completing startup |
| `--devtools-url <url>` | Attach to an existing Chrome DevTools endpoint (e.g. `http://127.0.0.1:9222`) |
| `--browser-url <url>` | Compatibility alias for `--devtools-url` |
| `--headless` | Launch Chrome headlessly (when not attaching via `--devtools-url`) |
| `--channel <name>` | Chrome channel for `chrome-devtools-mcp` to launch (e.g. `canary`) |
| `--no-isolated` | Disable `--isolated` when launching Chrome via `chrome-devtools-mcp` |
| `--timeout <ms>` | Navigation timeout in milliseconds (default: `30000`) |
| `--page-idx <n>` | Target page index in Chrome DevTools MCP |
| `--command <cmd>` | Runner command for Chrome DevTools MCP (default: `npx`) |
| `--mcp-package <pkg>` | Package spec for `npx` (default: `chrome-devtools-mcp@latest`) |
| `--chrome-features <list>` | Extra Chrome `--enable-features` entries merged with `WebMCPTesting,DevToolsWebMCPSupport` |
| `--server-arg <arg>` | Extra argument forwarded to `chrome-devtools-mcp` (repeatable) |
| `--registry-db <path>` | Override local SQLite registry DB path |
| `--no-registry` | Disable local registry persistence and `webmcp_search_registry` / `webmcp_execute_registry_tool` |
| `--telemetry-db <path>` | Override local SQLite telemetry DB path |
| `--no-telemetry` | Disable local SQLite telemetry logging |
| `--log-level <level>` | Relay log level: `off`, `error`, `warn` (default), `info`, `debug` |
| `--log-file <path>` | Append JSON-line logs to a file (also reads `WEBMCP_RELAY_LOG_FILE`) |
| `--no-log` | Disable relay logs (`off`) |
| `--verbose` | Sets relay log level to `debug` and inherits Chrome DevTools MCP `stderr` |
| `-h` / `--help` | Show CLI usage help |
