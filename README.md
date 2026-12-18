# Poteto War

Closed-loop adversarial multi-agent testing for MCP servers wired directly into live [PostHog MCP Analytics](https://posthog.com/mcp-analytics) (`$mcp_tool_call`) traces.

PostHog MCP Analytics observes traffic that hits your MCP server, and adversarial review challenges diffs, but neither closes the loop end to end on its own. `/poteto-war` wires native PostHog `$mcp_tool_call` telemetry into your server, launches five parallel adversarial fighter subagents against an isolated local harness, pulls live ClickHouse traces back out via the PostHog MCP, runs a live ClickHouse PII/secret leak scan, partitions fixes across disjoint parallel subagents, and proves the Round 1 to Round 2 delta directly in PostHog before real users or external agents hit production.

## Install

Install with the Vercel Skills CLI across Cursor, Claude Code, Codex, Antigravity, OpenCode, and other ADEs:

```bash
npx skills add tcxcx/poteto-war
```

Also bundled in [tcxcx/bald-potato-software-factory](https://github.com/tcxcx/bald-potato-software-factory) and proposed upstream for [cursor/plugins (`pstack`)](https://github.com/cursor/plugins).

## Closed-Loop Architecture

```mermaid
flowchart LR
    A["Phase 1: Wire $mcp_tool_call + Verify HTTP 200"] --> B["Phase 2: Boot Local War Harness (127.0.0.1)"]
    B --> C["Phase 3: Round 1 Five-Fighter Parallel Swarm"]
    C --> D["Phase 4: Live PostHog ClickHouse Forensics + PII Scan"]
    D --> E["Phase 5: Disjoint Parallel Root-Cause Fixes + Dual-Control Tests"]
    E --> F["Phase 6: Round 2 Re-Assault + Before/After Proof in PostHog"]
    F --> G["Phase 7: Zero-Regression Benchmark + QA Gate"]
```

## The Five Adversarial Fighters

| Fighter | Specialty | What It Attacks |
| :--- | :--- | :--- |
| **Fighter 1** | Scope, Auth & Read-Only Breacher | `tools/list` budget and annotations, `?read_only=true`, read-only JWTs, write escapes inside read-only tools, HITL self-approval fences, toolset boundaries, multi-tenant scope isolation. |
| **Fighter 2** | Input, Unicode, Malformed JSON & Schema Fuzzer | Malformed JSON, empty bodies, and truncated UTF-8 across every router (`-32700` Parse error), typo/unknown/`__proto__` keys (`backendFetchCount === 0`), oversized args (>64 KB / >128 KB) and HTTP 413 bodies, lone high surrogates, cross-layer nesting depth parity, strict `additionalProperties: false` schema audit. |
| **Fighter 3** | Burst Rate-Limit & Loop-Breaker Assassin | Concurrent bursts past quotas (HTTP 429, `Retry-After`, `RateLimit-*`, `-32029`), `X-Forwarded-For` spoofing, JSON-RPC batch size vs unit accounting, identical-success `LOOP_DETECTED` across both inline scripts and separate HTTP `Mcp-Session-Id` turns alongside advancing polling. |
| **Fighter 4** | Sandbox Escape, Timeout & Payload-Cap Specialist | Environment/filesystem/network/prototype escapes, concurrent `while (true) {}` timeout backstops and zero orphan child processes, `Promise.all` batch coalescing, 32 KB response cap and recursive `_internalMeta` / `_debug` stripping. |
| **Fighter 5** | Domain Workflow, Links & Anti-Leak Red-Teamer | Core domain flows and status-aware URLs, synthetic PII/secret injection into error paths, user-facing reply sanitizers (dangling prepositions, leaked tool names, raw error codes, infrastructure jargon), prompt injections. |

## Hard-Won PostHog MCP Telemetry Rules Baked In

1. **Send `api_key`, never `api_token`.** PostHog `/capture/` rejects `api_token` with HTTP `401` and fire-and-forget capture swallows it silently. Always run a 1-call live HTTP `200` smoke check before unleashing the swarm.
2. **Never spoof telemetry from the harness.** Every `$mcp_tool_call` event must come from the real server's production dispatch and HTTP ingress paths.
3. **Isolate `$mcp_client_name` per session.** Store client identity in a bounded `Map` keyed by session ID instead of mutating shared server state.
4. **Use all eight semantic `$mcp_error_type` buckets.** Keep `internal` at `0` for validation, permission, sandbox, timeout, and rate-limit errors.
5. **Prove zero PII leaks in ClickHouse, not on paper.** Never emit raw `$mcp_parameters` or `$mcp_response`, scrub secrets and PII before capture, hash `distinct_id` opaquely, and run the ClickHouse substring audit after every round (`skills/poteto-war/references/hogql-queries.md`).

## Real Battle Proof (BUFI MCP Server)

First full production run of `/poteto-war` against BUFI's Code Mode MCP server and PostHog Project `827917`:

| Metric | Round 1 | Round 2 | Result |
| :--- | :---: | :---: | :--- |
| Live `$mcp_tool_call` events ingested | 281 | 209 | 490 total native PostHog MCP Analytics events |
| Isolated `$mcp_client_name` fighters | 3 (shared-state clobber) | 5 / 5 | Per-session client isolation fixed |
| Unexpected `internal` errors | 5 | 0 | 100% eliminated |
| Oversized Code Mode payload (`huge_report`) | 129,062 B (leaked `_internalMeta` / `_debug`) | 2,057 B (0 leaks) | 98.4% payload reduction |
| Latency p95 | 40.22 ms | 27.82 ms | 30.8% lower p95 latency |
| Live ClickHouse PII/secret leaks | 0 | 0 | Verified directly in ClickHouse |

## License

MIT
