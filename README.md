# Poteto War

Closed-loop adversarial multi-agent testing for MCP servers and live bot channels wired directly into [PostHog MCP Analytics](https://posthog.com/mcp-analytics) (`$mcp_tool_call` and `$ai_generation`) traces.

PostHog MCP Analytics observes traffic that hits your server, and adversarial review challenges code changes. Neither closes the loop end to end on its own. `/poteto-war` wires native PostHog `$mcp_tool_call` telemetry into your server, launches five parallel adversarial fighter subagents against an isolated local war server (plus an optional sixth lane for live multichannel bot correlation), pulls live ClickHouse traces back out through the PostHog MCP, runs a ClickHouse PII and secret leak scan across server and browser events, partitions fixes across disjoint parallel subagents, and proves the Round 1 to Round 2 delta in PostHog before users or external agents hit production.

## Install

Install with the Vercel Skills CLI across Cursor, Claude Code, Codex, Antigravity, OpenCode, and other ADEs:

```bash
npx skills add tcxcx/poteto-war
```

This skill is also bundled in [tcxcx/bald-potato-software-factory](https://github.com/tcxcx/bald-potato-software-factory) and proposed upstream for [cursor/plugins (`pstack`)](https://github.com/cursor/plugins).

## Closed-loop architecture

```mermaid
flowchart LR
    A["Phase 1. Wire $mcp_tool_call and verify HTTP 200"] --> B["Phase 2. Boot local war server on 127.0.0.1"]
    B --> C["Phase 3. Round 1 five-fighter swarm and optional Fighter 6 live bot lane"]
    C --> D["Phase 4. Live ClickHouse forensics and server plus browser PII scan"]
    D --> E["Phase 5. Disjoint parallel root-cause fixes and dual-control tests"]
    E --> F["Phase 6. Round 2 re-assault and before-and-after proof in PostHog"]
    F --> G["Phase 7. Zero-regression benchmark and QA gate"]
```

## The adversarial fighters

| Fighter | Specialty | What it attacks |
| :--- | :--- | :--- |
| **Fighter 1** | Scope, auth, and read-only breacher | `tools/list` budget and annotations, `?read_only=true`, read-only JWTs, write escapes inside read-only tools, approval self-execution fences, toolset boundaries, and multi-tenant scope isolation. |
| **Fighter 2** | Input, Unicode, malformed JSON, and schema fuzzer | Malformed JSON, empty bodies, and truncated UTF-8 across every router (`-32700` Parse error), unknown and `__proto__` keys (`backendFetchCount === 0`), oversized decoded strings and HTTP 413 bodies, lone high surrogates, cross-layer nesting depth parity, and strict `additionalProperties: false` schema checks. |
| **Fighter 3** | Burst rate-limit and loop-breaker assassin | Concurrent bursts past quotas (HTTP 429, `Retry-After`, `RateLimit-*`, `-32029`), `X-Forwarded-For` spoofing, JSON-RPC batch size versus unit accounting, and identical-success `LOOP_DETECTED` across inline scripts and separate HTTP `Mcp-Session-Id` turns alongside advancing polling. |
| **Fighter 4** | Sandbox escape, timeout, and payload-cap specialist | Environment, filesystem, network, and prototype escapes, concurrent `while (true) {}` timeout backstops with zero orphan child processes, `Promise.all` batch coalescing, 32 KB response cap, and recursive `_internalMeta` and `_debug` stripping. |
| **Fighter 5** | Domain workflow, links, and anti-leak red-teamer | Core domain flows and status-aware URLs, synthetic PII and secret injection into error paths, user-facing reply sanitizers (dangling prepositions, leaked tool names, raw error codes, infrastructure jargon), and prompt injections. |
| **Fighter 6 (optional)** | Multichannel and live bot correlator | Synthetic live chat testing (Grok, WhatsApp, Slack, Telegram, Discord, or web chat) correlated against `$mcp_tool_call` and `$ai_generation` in ClickHouse over an exact ISO-8601 UTC window, catching silent history-vs-memory false positives, system-prompt scope lockouts hiding mounted Code Mode tools, and server or browser PII leaks. |

## Field-tested PostHog MCP telemetry rules

1. **Send `api_key`, never `api_token`.** PostHog `/capture/` rejects `api_token` with HTTP `401` and fire-and-forget capture swallows it silently. Run a single live HTTP `200` smoke check before starting the swarm.
2. **Never spoof telemetry from the test runner.** Every `$mcp_tool_call` event must come from the server's production dispatch and HTTP ingress paths.
3. **Isolate `$mcp_client_name` per session.** Store client identity in a bounded `Map` keyed by session ID instead of mutating shared server state.
4. **Use all eight semantic `$mcp_error_type` buckets.** Keep `internal` at `0` for validation, permission, sandbox, timeout, and rate-limit errors.
5. **Test persistent memory in a fresh thread.** When a memory write tool returns `ok: false` or posts a warning reaction, a same-thread recall prompt still passes by reading recent chat history. Correlate the write event in ClickHouse and verify recall in a clean session.
6. **Check system prompts against mounted tools.** Live bots often refuse capabilities because an outdated system prompt claims a domain is unavailable even though the Code Mode tool is mounted and authorized.
7. **Prove zero PII leaks in ClickHouse across server and browser events.** Never emit raw `$mcp_parameters` or `$mcp_response`, scrub secrets and PII before capture, hash `distinct_id` opaquely, and run the ClickHouse substring queries in [`skills/poteto-war/references/hogql-queries.md`](./skills/poteto-war/references/hogql-queries.md) after every round.

## Sample battle results (production Code Mode MCP server)

Anonymized metrics from a closed-loop `/poteto-war` run against a production Code Mode MCP server:

| Metric | Round 1 | Round 2 | Result |
| :--- | :---: | :---: | :--- |
| Live `$mcp_tool_call` events ingested | 281 | 209 | 490 native PostHog MCP Analytics events |
| Isolated `$mcp_client_name` fighters | 3 (shared-state clobber) | 5 of 5 | Per-session client isolation fixed |
| Unexpected `internal` errors | 5 | 0 | 100% eliminated |
| Oversized Code Mode payload | 129,062 B (leaked internal debug keys) | 2,057 B (0 leaks) | 98.4% payload reduction |
| Latency p95 | 40.22 ms | 27.82 ms | 30.8% lower p95 latency |
| Live ClickHouse PII and secret leaks | 0 | 0 | Verified directly in ClickHouse |

## License

MIT
