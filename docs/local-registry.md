# Local Tool Registry

[Back to README](../README.md) · [Configuration & Modes](configuration-and-modes.md) · [Agent Skill](../SKILL.md)

`webmcp-relay` keeps a local SQLite registry of WebMCP tools discovered over time. This adds a Web Intents-style lookup layer: a user-agent-local list of sites and capabilities that can be searched globally, not only on the active page.

## Search & Ranking

Registry search uses SQLite FTS5 with BM25 ranking over:

- Tool name
- Title
- Description
- Site URL and origin
- Input-schema text

The relay relies directly on SQLite FTS5 BM25 ranking rather than implementing its own ranking algorithm.

> [!NOTE]
> The registry is local by default and is **not** a crawler. It only indexes tools from pages `webmcp-relay` has opened, refreshed, or seeded through evals.

## Lifecycle & MCP Tools

### Discovery Updates

- `open_page` navigates to a page, discovers its WebMCP tools, and stores or updates them in the registry (including last-seen time and current metadata).
- `webmcp_open_site` acts as a compatibility alias for `open_page`.
- `webmcp_refresh_tools` refreshes the active page's tools and updates the registry.

### Usage Tracking

Calling a discovered tool updates `useCount` and `lastUsed` in the registry across all execution paths:

- Dynamic page tools (`webmcp_tool_*`)
- Stable fallback calls (`webmcp_call_tool`)
- Registry-driven execution (`webmcp_execute_registry_tool`)

### Global Lookup & Execution

- `webmcp_search_registry`: Searches the SQLite FTS5 index by task, intent, tool name, description, URL, or input schema fields.
- `webmcp_execute_registry_tool`: Opens the stored site URL, refreshes its current WebMCP tools, verifies the registered tool still exists, and then executes it.

## Storage Paths & Flags

Default registry database path:

- **macOS:** `~/Library/Application Support/webmcp-relay/registry.sqlite`
- **Linux / other:** `$XDG_DATA_HOME/webmcp-relay/registry.sqlite` or `~/.local/share/webmcp-relay/registry.sqlite`

Override the path:

```sh
npx -y webmcp-relay --registry-db /path/to/registry.sqlite
```

Disable registry persistence and lookup tools (`webmcp_search_registry`, `webmcp_execute_registry_tool`):

```sh
npx -y webmcp-relay --no-registry
```

## CLI Inspection Commands

Inspect any local registry database from the CLI:

```sh
webmcp-relay registry stats --registry-db ./registry.sqlite
webmcp-relay registry list --registry-db ./registry.sqlite
webmcp-relay registry search "filter POST server logs" --registry-db ./registry.sqlite
webmcp-relay registry show webmcp_2a78e9273019e1f9 --registry-db ./registry.sqlite
```

From a local checkout without global install:

```sh
node ./src/webmcp-relay.js registry search "filter server logs" --registry-db ./registry.sqlite
```

All registry inspection commands (`stats`, `list`, `search`, `show`) support `--json` (as well as `--limit` / `-n` on `list` and `search`, `--query` / `-q` on `search`, and `--id` on `show`).
