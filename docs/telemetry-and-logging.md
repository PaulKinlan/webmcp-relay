# Telemetry & Relay Logging

[Back to README](../README.md) · [Evals & Agent Harnesses](evals-and-harnesses.md)

## Local SQLite Telemetry

`webmcp-relay` can log local telemetry events for discovery, lookup, execution, and eval runs. Telemetry is stored in SQLite and stays local.

### Logged Event Types

- `open_site`
- `refresh_tools`
- `search_registry`
- `call_site_tool`
- `call_dynamic_tool`
- `call_chrome_tool`
- `execute_registry_tool`
- `eval_case`

### Storage Paths & Flags

Default telemetry database path:

- **macOS:** `~/Library/Application Support/webmcp-relay/telemetry.sqlite`
- **Linux / other:** `$XDG_DATA_HOME/webmcp-relay/telemetry.sqlite` or `~/.local/share/webmcp-relay/telemetry.sqlite`

Override the telemetry path:

```sh
npx -y webmcp-relay --telemetry-db /path/to/telemetry.sqlite
```

Disable telemetry logging:

```sh
npx -y webmcp-relay --no-telemetry
```

## Structured Relay Logging

Because the MCP STDIO transport uses `stdout`, relay logs are written to `stderr` and optionally appended to a file. Logs are JSON lines with `time`, `level`, `component`, `event`, and event-specific fields.

### Enabling & Configuring Logs

Enable operator logs on `stderr`:

```sh
npx -y webmcp-relay --headless --channel canary --log-level info
```

Write logs to a file as well:

```sh
npx -y webmcp-relay \
  --headless \
  --channel canary \
  --log-level info \
  --log-file ./reports/relay.jsonl
```

Configure logging via environment variables:

```sh
WEBMCP_RELAY_LOG_LEVEL=debug WEBMCP_RELAY_LOG_FILE=./reports/relay.jsonl \
  npx -y webmcp-relay --headless --channel canary
```

### Log Levels & Verbose Mode

- Supported levels: `off`, `error`, `warn` (default), `info`, and `debug`.
- `--no-log` sets the log level to `off`.
- `--verbose` implies `debug` relay logs and also inherits Chrome DevTools MCP `stderr`.

### Useful Relay & DevTools Events

- `process.start`
- `server.connect.start`
- `open_site.start` / `open_site.done`
- `refresh_tools.start` / `refresh_tools.done`
- `tools.list_changed`
- `search_registry.start` / `search_registry.done`
- `execute_registry_tool.start` / `execute_registry_tool.done`
- `call_dynamic_tool.start` / `call_dynamic_tool.done`
- `call_chrome_tool.start` / `call_chrome_tool.done`
- `devtools` component events such as `connect.start`, `navigate.done`, and `webmcp_tool.execute.done`
