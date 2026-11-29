# Evals & Agent Harnesses

[Back to README](../README.md) · [Telemetry & Logging](telemetry-and-logging.md) · [Commands & Verification](commands-and-verification.md)

`webmcp-relay` includes four eval modes: deterministic browser evals, offline registry search-quality evals, LLM-in-the-loop agent evals, and external agent harness evals (Codex, Claude Code, Gemini CLI).

> [!IMPORTANT]
> Always put `npm`'s `--` separator before eval case paths and flags—for example, `npm run eval:harness:codex -- --log-level debug`, not `npm run eval:harness:codex --log-level debug`. Without `--`, `npm` can consume flags before `webmcp-relay` sees them.

## Deterministic Browser Evals (`eval run`)

Run a single deterministic eval:

```sh
npx -y webmcp-relay eval run evals/analytics-dashboard.json \
  --headless \
  --channel canary \
  --report ./reports/latest.json
```

Run all bundled deterministic evals locally:

```sh
npm run eval:all -- --headless --channel canary --report ./reports/latest.json
```

These deterministic evals do not use an LLM. They verify browser discovery, registry lookup, execution plumbing, latency, Node version, git SHA, registry DB path, and telemetry DB path.

### Eval Case Shape

```json
{
  "id": "analytics-filter-post-errors",
  "intent": "filter POST server logs with status 500",
  "siteUrl": "https://googlechromelabs.github.io/webmcp-tools/demos/analytics-dashboard/",
  "expectedToolNames": ["query"],
  "expectedUrlIncludes": "analytics-dashboard",
  "input": {
    "method": "POST",
    "status": "500",
    "groupBy": "status",
    "measure": "count",
    "chartType": "table"
  },
  "expectedOutputIncludes": ["Query applied"]
}
```

`expectedUrlIncludes` is optional but useful when different sites expose tools with the same name, for example `search_location`.

## Local Registry Search-Quality Evals (`eval search`)

Run local registry search-quality evals:

```sh
npx -y webmcp-relay eval search evals/search/registry-search-quality.json \
  --report ./reports/search-quality.json
```

Search-quality evals do not use Chrome or an LLM. They seed a local SQLite registry with fixture tools, run intent queries, and score whether the expected tool appears within the required rank. Reports include top-1 rate, success rate, mean reciprocal rank (MRR), average matched rank, average latency, full ranked matches, and breakdowns by tags such as `exact`, `fuzzy`, `schema`, and `ambiguous`.

### Search Eval Case Shape

```json
{
  "id": "registry-search-quality-baseline",
  "tools": [
    {
      "id": "analytics-query",
      "url": "https://googlechromelabs.github.io/webmcp-tools/demos/analytics-dashboard/",
      "name": "query",
      "description": "Filter server logs by HTTP status code"
    }
  ],
  "cases": [
    {
      "id": "exact-analytics-post-500",
      "query": "filter POST server logs with status 500",
      "expectedToolIds": ["analytics-query"],
      "maxRank": 1,
      "tags": ["exact", "analytics"]
    }
  ]
}
```

This provides a repeatable baseline for improving lookup later. A future vector or hybrid search implementation can run the same evals and compare top-1 rate, MRR, tag-level failures, and latency against the current SQLite FTS5/BM25 baseline.

## LLM-in-the-Loop Agent Evals (`eval agent`)

```sh
OPENAI_API_KEY=... npm run eval:agent -- evals/agent/pizza-maker.json \
  --headless \
  --channel canary \
  --model "$WEBMCP_RELAY_AGENT_MODEL" \
  --report ./reports/agent-latest.json
```

Agent evals connect an MCP client to `webmcp-relay`, give the LLM a goal and the current MCP tool list, and ask it to return one JSON decision per step: `list_tools`, `call_tool`, or `finish`. Reports include the actual MCP `listTools` calls, `callTool` calls, `tools/list_changed` notifications, tool arguments, tool output, LLM decisions, and scoring. (Additional provider options such as `--provider`, `--base-url`, `--api-key-env`, `--max-steps`, `--temperature`, and `--no-response-format` are also supported.)

## External Agent Harness Evals (`eval harness`)

Harness evals run real MCP-capable agents such as Codex, Claude Code, or Gemini CLI against `webmcp-relay`. Use them when you want to verify whether an external agent actually discovers and calls the right tools end to end.

Harness runs default to `--channel canary` because current WebMCP invocation support is behind Chrome feature flags. When `webmcp-relay` launches Chrome, it always forwards:

```sh
--enable-features=WebMCPTesting,DevToolsWebMCPSupport
```

If you pass `--devtools-url`, the relay connects to the DevTools port of an existing Chrome instance instead of launching Chrome; start that browser yourself with the same feature flags (see [Attach To Existing Chrome](configuration-and-modes.md#attach-to-existing-chrome)).

### Fast Path

Run one Codex eval:

```sh
npm run eval:harness:codex -- evals/agent/pizza-maker.json
```

Score the previous Codex run without knowing any paths:

```sh
npm run eval:harness:codex score
```

The equivalent explicit score shortcut is:

```sh
npm run eval:harness:codex:score
```

Run one Codex eval with debug relay logs and a named output directory:

```sh
npm run eval:harness:codex -- evals/agent/pizza-maker.json \
  --out ./reports/codex-smoke \
  --headless \
  --channel canary \
  --log-level debug \
  --report ./reports/codex-smoke/report.json
```

The command prints progress to the terminal on `stderr` and writes the full JSON run report to `stdout`. `--report` also saves that report to a file.

Watch relay activity while the eval is running:

```sh
tail -f ./reports/codex-smoke/agent-pizza-large-bbq/relay.jsonl
```

Re-score the same run from telemetry:

```sh
npm run eval:harness:codex:score -- --source telemetry
```

Run all bundled agent evals (when no case file is passed, harness runs default to `evals/agent/*.json`):

```sh
npm run eval:harness:codex -- \
  --out ./reports/codex-harness-run \
  --headless \
  --channel canary \
  --log-level info \
  --report ./reports/codex-harness-run/report.json
```

### Supported Harnesses

Codex:

```sh
npm run eval:harness:codex -- evals/agent/pizza-maker.json \
  --out ./reports/codex-harness \
  --headless \
  --channel canary
```

Claude Code:

```sh
npm run eval:harness:claude -- evals/agent/pizza-maker.json \
  --out ./reports/claude-harness \
  --headless \
  --channel canary
```

Gemini CLI:

```sh
npm run eval:harness:gemini -- evals/agent/pizza-maker.json \
  --out ./reports/gemini-harness \
  --headless \
  --channel canary
```

Equivalent long form:

```sh
npm run eval:harness -- run codex evals/agent/pizza-maker.json \
  --out ./reports/codex-harness \
  --headless \
  --channel canary
```

When using the generic `eval:harness` npm script, put `npm`'s `--` separator before the harness subcommand and options. The shortcut scripts already include the subcommand, so their `--` separator goes before case files and options.

### Output Files

Every harness run creates one output directory, and each case gets a case subdirectory:

```text
reports/codex-smoke/
  harness-run.json
  report.json
  agent-pizza-large-bbq/
    case.json
    prompt.md
    mcp-config.json
    runner-command.sh
    relay.jsonl
    codex-stdout.txt
    codex-stderr.txt
    registry.sqlite
    telemetry.sqlite
    transcript.json
```

Key files in each case directory:

- `mcp-config.json`: MCP config for the harness
- `prompt.md`: task prompt given to the agent
- `case.json`: original eval case definition
- `runner-command.sh`: exact harness command that was run
- `<harness>-stdout.txt`: captured harness `stdout`
- `<harness>-stderr.txt`: captured harness `stderr`
- `relay.jsonl`: relay server logs for debugging discovery and tool calls
- `registry.sqlite`: per-case local tool registry
- `telemetry.sqlite`: per-case telemetry DB for tool-call scoring
- `transcript.json`: optional strict-scoring transcript written by the harness

`--log-level debug` makes `relay.jsonl` more detailed. It does not stream relay logs to `stdout` because MCP STDIO uses `stdout` for protocol messages and the eval command uses `stdout` for the JSON report. The CLI prints high-level progress to `stderr` and writes detailed logs to the case directory.

### Scoring

`eval harness run` scores automatically after running the harness. Re-run scoring to inspect a run again or switch scoring sources:

```sh
npm run eval:harness:codex score
npm run eval:harness:codex:score
npm run eval:harness:claude:score
npm run eval:harness:gemini:score
```

Score the previous run regardless of harness:

```sh
npm run eval:harness:score
```

Each harness run writes latest-run pointers under `reports/`, so score commands can locate the last run even when a custom `--out` directory was used.

Scoring modes:

- `--source auto`: uses `transcript.json` when present, otherwise falls back to relay telemetry (default).
- `--source transcript`: requires transcript files and gives strict scoring, including output text and finish state.
- `--source telemetry`: scores tool calls from `telemetry.sqlite`; works even when the external harness cannot write transcripts, but output text and finish-state criteria are reported as unscored.

Write the score report to a file:

```sh
npm run eval:harness:codex:score -- \
  --source telemetry \
  --report ./reports/codex-smoke/score.json
```

### Dry Run

Check the generated commands and MCP config without invoking a model:

```sh
npm run eval:harness:codex -- evals/agent/pizza-maker.json \
  --out ./reports/codex-dry-run \
  --headless \
  --channel canary \
  --dry-run
```

Then inspect:

```sh
cat ./reports/codex-dry-run/agent-pizza-large-bbq/runner-command.sh
cat ./reports/codex-dry-run/agent-pizza-large-bbq/mcp-config.json
```

### Manual Harness Runs

Prepare a harness directory when you want to run an external client yourself:

```sh
npm run eval:harness -- prepare evals/agent/pizza-maker.json \
  --out ./reports/manual-harness \
  --harness codex \
  --headless \
  --channel canary
```

Configure the harness with the case `mcp-config.json`, start a fresh session, and paste the case `prompt.md`. The prompt instructs the agent to use `webmcp-relay` tools and, when possible, write `transcript.json` with tool calls, outputs, and final answer.

### Agent Case Shapes

Direct site interaction case (`evals/agent/pizza-maker.json` shape):

```json
{
  "id": "agent-pizza-large-bbq",
  "goal": "Make the pizza large and set its style to BBQ.",
  "siteUrl": "https://googlechromelabs.github.io/webmcp-tools/demos/pizza-maker/",
  "successCriteria": {
    "mustCallMcpTools": ["open_page"],
    "mustCallWebmcpTools": ["set_pizza_size", "set_pizza_style"],
    "mustIncludeOutputs": ["Set pizza size to Large", "Changed pizza style to BBQ"]
  }
}
```

Seeded registry lookup case (`seedSites` + `resetUrl`):

```json
{
  "id": "agent-registry-leather-return-policy",
  "goal": "Using tools that may have been discovered previously, check the return policy.",
  "seedSites": ["https://googlechromelabs.github.io/webmcp-tools/demos/leather-bag"],
  "resetUrl": "https://example.com/",
  "successCriteria": {
    "mustCallMcpTools": ["webmcp_search_registry", "webmcp_execute_registry_tool"],
    "mustIncludeOutputs": ["30-Day Guarantee"]
  }
}
```
