# Commands, Chrome Notes & Verification

[Back to README](../README.md) · [Configuration & Modes](configuration-and-modes.md) · [Evals & Harnesses](evals-and-harnesses.md)

## Local Commands Cookbook

Install dependencies:

```sh
npm install
```

Run the relay locally (dynamic mode):

```sh
npm run relay -- --headless --channel canary
```

Run with an explicit registry DB:

```sh
npm run relay -- --headless --channel canary --registry-db ./registry.sqlite
```

Run in stable mode:

```sh
npm run relay:stable -- --headless --channel canary
```

Inspect a local registry DB:

```sh
node ./src/webmcp-relay.js registry search "filter server logs" --registry-db ./registry.sqlite
```

Run a bundled deterministic eval:

```sh
npm run eval -- evals/analytics-dashboard.json --headless --channel canary
```

Run the full bundled deterministic eval suite:

```sh
npm run eval:all -- --headless --channel canary
```

Run the bundled registry search-quality eval:

```sh
npm run eval:search -- evals/search/registry-search-quality.json --report ./reports/search-quality.json
```

Run an LLM-in-the-loop agent eval:

```sh
npm run eval:agent -- evals/agent/pizza-maker.json --headless --channel canary --model "$WEBMCP_RELAY_AGENT_MODEL"
```

Run an external Codex-style harness eval and score it:

```sh
npm run eval:harness:codex -- evals/agent/pizza-maker.json --out ./reports/harness-run --headless --channel canary --report ./reports/harness-run-report.json
npm run eval:harness:codex score
```

Run the direct Chrome DevTools MCP smoke test (discovers page tools without the relay layer):

```sh
npm run smoke:devtools -- \
  --headless \
  --channel canary \
  --url https://googlechromelabs.github.io/webmcp-tools/demos/analytics-dashboard/
```

Call a page WebMCP tool directly through Chrome DevTools MCP:

```sh
npm run smoke:devtools -- \
  --headless \
  --channel canary \
  --call query \
  --input '{"method":"POST","status":"500","groupBy":"status","measure":"count","chartType":"table"}'
```

## Chrome Version Note

On the verified local machine, default Chrome 148 can list WebMCP tools but cannot invoke them: it returns `Protocol error (WebMCP.invokeTool): 'WebMCP.invokeTool' wasn't found`. Chrome Canary 150 works for both listing and executing WebMCP tools (alongside `--enable-features=WebMCPTesting,DevToolsWebMCPSupport` and `--category-experimental-webmcp`).

## Verified Locally

- **Dynamic relay:** Verified by connecting an MCP client over STDIO, calling `open_page`, receiving `notifications/tools/list_changed`, and calling the dynamically exposed `webmcp_tool_query`.
- **Registry lookup:** Verified by opening the analytics dashboard demo, searching for `filter POST server logs`, receiving the stored `query` tool match, and executing it via `webmcp_execute_registry_tool`.
- **Eval runner:** Verified against `evals/analytics-dashboard.json`; discovery, lookup top-1, and execution all passed.
- **Stable relay:** Verified by connecting an MCP client over STDIO, listing `open_page`, `webmcp_open_site`, `webmcp_refresh_tools`, `webmcp_list_tools`, and `webmcp_call_tool`, discovering the page tool `query`, and calling it.

## Unit Tests

```sh
npm test
```

The unit tests (`node --test`) use fake bridges for relay behavior, so they do not launch or require Chrome.
