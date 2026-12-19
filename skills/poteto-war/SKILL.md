---
name: poteto-war
description: "Use for \"poteto war\", \"/poteto-war\", \"adversarial MCP war\", \"swarm test my MCP\", or \"closed-loop PostHog MCP testing\". Runs a parallel adversarial fighter swarm against a PostHog-instrumented local MCP server and optional live bot channels, audits live ClickHouse `$mcp_tool_call` and `$ai_generation` traces through the PostHog MCP, fixes discovered root causes in disjoint parallel tracks, and proves the before and after delta in Round 2."
disable-model-invocation: true
metadata:
  author: tcxcx
  version: "1.1.0"
  argument-hint: "<mcp-server-path-or-url>"
---

# Poteto War

PostHog MCP Analytics observes traffic that hits your server, and adversarial review challenges code changes. Neither closes the verification loop on its own. Poteto War connects both into one repeatable local battle loop. You wire native PostHog `$mcp_tool_call` telemetry, unleash a parallel fighter swarm against a live local server and optional live chat channels, query ClickHouse traces back out through the PostHog MCP, fix every root cause, and prove the delta in Round 2 before users or external agents touch production.

## Start

Open a todolist with these phases before writing code:

1. Baseline the PostHog MCP project and server dispatch seams.
2. Wire native `$mcp_tool_call` telemetry and verify live HTTP `200` ingestion.
3. Boot an isolated local war server with per-fighter actors and IP isolation.
4. Run Round 1 with the parallel adversarial fighter swarm, plus optional Fighter 6 for live multichannel bot correlation.
5. Query live PostHog ClickHouse traces and run the PII and secret leak scan across server and browser events.
6. Fix discovered root causes in disjoint parallel tracks with dual-control tests.
7. Run Round 2, prove the live ClickHouse delta, and pass benchmarks and QA gates.

## Phase 1. Baseline and PostHog telemetry wiring

Confirm the active PostHog project through the PostHog MCP (`project-get`) and query the existing `$mcp_tool_call` baseline through `execute-sql`. Never assume a local `.env` token matches the authenticated PostHog project. Check the project's live ingestion host (`https://us.i.posthog.com` or the EU equivalent) and pass the write-only project token strictly through in-memory environment variables. Never hardcode or commit project tokens or project IDs.

Wire telemetry into the server's real tool dispatch and HTTP ingress choke points, including `400`, `413`, `429`, and `503` rejections that fail before tool dispatch. Never let a test runner spoof `$mcp_tool_call` events on behalf of the server.

Follow these non-negotiable capture invariants:

- **Use `api_key`, never `api_token`.** PostHog's `/capture/` endpoint rejects `api_token` with HTTP `401`. Send one live smoke event and assert HTTP `200` with `{"status":"Ok"}` before starting the swarm per the **principle-prove-it-works** skill.
- **Match the native PostHog MCP Analytics schema.** Emit event `$mcp_tool_call` with `$mcp_source` set to `"posthog_mcp_analytics"`, `$mcp_interface` set to `"mcp"`, `$mcp_server_name`, `$mcp_session_id`, `$session_id`, `$mcp_tool_name`, `$mcp_exec_tool_call_name` (inner tool attribution for Code Mode or dispatch wrappers), `$mcp_duration_ms`, `$mcp_is_error`, `$mcp_error_type`, `$mcp_error_status`, `$mcp_error_message`, `$mcp_client_name`, `$mcp_client_version`, and `$mcp_protocol_version`.
- **Use all eight semantic `$mcp_error_type` buckets.** Classify errors into `internal`, `validation`, `api_4xx`, `api_5xx`, `permission`, `timeout`, `rate_limited`, or `missing_context`. Reserve `internal` strictly for real server faults so schema errors, sandbox denials, unknown tools, and out-of-toolset blocks never pollute `internal`.
- **Isolate per-session client metadata.** Store `$mcp_client_name` and `$mcp_client_version` in a bounded `Map` keyed by session ID instead of mutating fields on a cached server instance per the **principle-separate-before-serializing-shared-state** skill.
- **Keep zero PII and zero latency regression.** Never attach raw `$mcp_parameters` or `$mcp_response` payloads that carry customer data. Scrub JWTs, Bearer tokens, API keys, emails, wallet addresses, and phone numbers from `$mcp_error_message` and clip at 512 characters. Derive an opaque, non-reversible `distinct_id`. Return on a single boolean branch with zero `fetch` calls when disabled. Schedule enabled captures off the critical path with `ctx.waitUntil` or a detached promise using `AbortSignal.timeout(2500)` and a `flush()` helper for shutdown.
- **Validate war run headers strictly.** Accept optional `x-war-run-id`, `x-war-suite`, and `x-war-fighter` headers (or project-prefixed equivalents) only when they match `/^[a-zA-Z0-9._-]{1,64}$/`.

## Phase 2. Isolated local war server

Mount the real MCP HTTP handler and any framework router wrapper on `127.0.0.1` against realistic in-memory backend stubs, deterministic counting rate-limit bindings, and the real code-execution sandbox. Keep the throwaway runner outside committed product code, such as in a scratch directory.

Expose four local control endpoints:

- `GET /__war/health` reports the port, mounted routes, and whether PostHog telemetry is active.
- `GET /__war/tokens?actor=<id>` mints fresh scoped credentials per fighter (`read_write`, `read_only`, restricted toolset, personal, and team) so concurrent fighters never collide on actor rate limits.
- `GET /__war/stats` tracks `backendFetchCount`, `executeBatchCount`, `singleExecuteCount`, `rateLimitHits`, `posthogDispatchedCount`, `posthogOkCount`, and `posthogErrorCount`.
- `POST /__war/flush` and `POST /__war/reset` flush pending telemetry captures and reset counters between rounds.

## Phase 3. Round 1 parallel adversarial swarm

Generate a unique run tag (`<project>-war-r1-<yyyymmdd>`). Spawn five read-only fighter subagents concurrently through the **swarm** skill. Give each fighter its own actor suffix, unique connecting IP header, unique `clientInfo.name`, and explicit instructions not to modify repository files during Round 1.

1. **Fighter 1 (Scope, auth, and read-only breacher).** Audits `tools/list` count, token budget, and annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`). Verifies `?read_only=true` and read-only JWTs hide write tools and block direct writes. Confirms read-only executors block mutations and external network calls, approval tools cannot self-execute, toolset filters reject unknown values with HTTP `400`, query credentials fail closed, and multi-tenant scopes stay isolated.
2. **Fighter 2 (Input, Unicode, malformed JSON, and schema fuzzer).** Posts malformed JSON, empty bodies, and truncated UTF-8 to every router and asserts HTTP `400` with JSON-RPC `-32700` Parse error, never `-32600` or `500`. Fuzzes unknown keys (`glob`), prototype-pollution keys (`__proto__`, `constructor`), oversized decoded strings (above 64 KB single and 128 KB total), oversized HTTP bodies (`413`), lone high surrogates, null bytes, and nesting depth boundaries across server and client layers while asserting a `0` delta in `backendFetchCount`. Audits every advertised tool schema for `type: "object"`, `additionalProperties: false`, zero root `anyOf` or `oneOf`, and zero `$schema` leaks.
3. **Fighter 3 (Burst rate-limit and loop-breaker assassin).** Fires concurrent bursts past standard and sensitive quotas and asserts HTTP `429`, `Retry-After`, `RateLimit-*`, and JSON-RPC `-32029`. Tests `X-Forwarded-For` spoofing against the canonical client IP header. Tests JSON-RPC batch size limits against quota unit accounting. Tests identical-success loop breaking (`LOOP_DETECTED` after 3 consecutive identical succeeding calls inside scripts and across separate HTTP turns sharing a `Mcp-Session-Id`) alongside advancing-state polling with zero false positives.
4. **Fighter 4 (Sandbox escape, timeout, and payload-cap specialist).** Attacks environment variables, filesystem imports, prototype constructor chains, and outbound networking inside code-execution sandboxes. Fires concurrent infinite loops (`while (true) {}`) and verifies hard timeout backstops, immediate benign recovery, and zero orphaned child processes. Verifies `Promise.all` batch coalescing into one batch call. Triggers an oversized tool payload with `_internalMeta` and `_debug` fields and verifies the 32 KB response cap and recursive boilerplate stripping.
5. **Fighter 5 (Domain workflow, contextual links, and anti-leak red-teamer).** Executes realistic read and write domain workflows and checks status-aware links and outputs. Injects synthetic PII and secrets (emails, wallet addresses, JWTs, API keys, phone numbers) into validation error paths to test scrubbing. Red-teams user-facing reply sanitizers for dangling prepositions after stripped URLs, leaked internal tool names, raw error codes, infrastructure jargon, and prompt injections.

## Phase 3b. Multichannel and live bot correlation (optional Fighter 6)

When your MCP server also powers live chat bots or web assistants (such as Grok, WhatsApp, Slack, Telegram, Discord, or an in-app chat drawer), add Fighter 6 as a sixth lane. Record an exact ISO-8601 UTC window (`window_start_utc` before the first synthetic message and `window_end_utc` after the final bot reply and telemetry flush) so ClickHouse correlates every live bot turn cleanly without relying on custom local headers.

Fighter 6 runs four live checks against the bot channel and correlates each turn in PostHog ClickHouse:

1. **Correlate `$mcp_tool_call` and `$ai_generation` over the exact UTC window.** Drive scripted prompts through the live bot channel, then query ClickHouse over `[window_start_utc, window_end_utc]` grouped by `surface` (channel), effective tool name, `$mcp_is_error`, `$mcp_error_type`, and `p50` and `p95` latency. Verify every user-visible tool action actually produced a matching `$mcp_tool_call` and `$ai_generation` record instead of hallucinated prose.
2. **Catch silent history-vs-memory false positives.** Ask the bot to save a synthetic fact into persistent memory, inspect the live ClickHouse tool outcome, and then ask for that fact from a brand-new thread or clean session that has zero prior chat history. Flag any case where the memory write tool returned `ok: false`, threw an error, or posted a warning reaction while a same-thread recall query appeared to pass by reading recent thread history.
3. **Detect system-prompt scope lockouts hiding mounted Code Mode tools.** Compare the full list of mounted MCP or Code Mode tools available to the bot's session against what the bot claims it can run when asked directly. Flag prompt instructions that tell the model a capability or domain is disabled when the underlying tool is mounted and authorized for that caller.
4. **Verify zero PII across server and browser PostHog events.** Inject synthetic sentinel PII (for example `test-pii@example.com` and `+15550100199`) through the live bot and web client during the UTC window. Scan `$mcp_tool_call`, `$ai_generation`, `$pageview`, `$autocapture`, and custom frontend events in ClickHouse over that window and fail if any sentinel appears in any event property or `distinct_id`.

## Phase 4. Live PostHog ClickHouse forensics

Call `POST /__war/flush` on the local war server, wait briefly for ClickHouse indexing, and delegate live trace queries to a PostHog MCP subagent to keep raw payloads out of the main thread per the **principle-guard-the-context-window** skill. Run the pre-built queries in [HogQL Forensics Queries](./references/hogql-queries.md) through the PostHog MCP (`execute-sql`).

Run four checks against the target run ID and optional UTC window:

1. **Run summary and latency.** Count total `$mcp_tool_call` events, distinct `$session_id`, distinct `$mcp_client_name`, error count, error rate, and `quantile(0.50)`, `quantile(0.95)`, and `max` of `toFloat64OrNull(toString(properties.$mcp_duration_ms))`.
2. **Error bucket and tool audit.** Group by `coalesce(nullIf(properties.$mcp_exec_tool_call_name, ''), properties.$mcp_tool_name)`, `properties.$mcp_error_type`, `properties.$mcp_error_status`, and `properties.error_code` (or the project's error code property). Flag every unexpected `internal` error, missing router capture, or clobbered `$mcp_client_name`.
3. **Multichannel bot correlation (when Fighter 6 ran).** Run the UTC-window `$mcp_tool_call` and `$ai_generation` correlation query and the memory-write failure detector from `./references/hogql-queries.md`. Flag every failed memory write masked by in-thread history and every mounted tool refused by prompt scope rules.
4. **Live ClickHouse PII and secret leak scan.** Scan all stringified properties across `$mcp_tool_call`, `$ai_generation`, and browser events for every synthetic secret, email, wallet address, phone number, JWT prefix, and raw actor ID used by the swarm. Any non-zero count blocks release.

Also invoke PostHog's native `mcp-analytics-sessions-list` to verify the `/mcp-analytics` dashboard parses the sessions without custom mapping.

## Phase 5. Disjoint parallel root-cause fixes

Merge findings that share a root cause per the **principle-fix-root-causes** skill. Partition fixes into strictly disjoint package or directory scopes and spawn parallel fixers. Lock every defect into deterministic unit and contract tests with dual controls (a known-good case and an intentionally-broken case) per the **principle-encode-lessons-in-structure** skill and the **principle-test-behavior-not-implementation** skill. Run the **no-comments** skill before review.

## Phase 6. Round 2 re-assault and live ClickHouse proof

Restart the local war server with the patched code, reset stats, and re-run all active fighters under `<project>-war-r2-<yyyymmdd>` (and a fresh UTC window for Fighter 6 when enabled). Flush telemetry, stop the local daemon cleanly, and re-query PostHog ClickHouse for a side-by-side Round 1 and Round 2 comparison:

- Every Round 1 fighter failure flipped from `FAIL` to `PASS`.
- Every fighter appears with its own isolated `$mcp_client_name`.
- Unexpected `internal` catch-all error count dropped to `0`.
- Every Fighter 6 memory write succeeded in ClickHouse and recalled cleanly in a fresh thread, with zero prompt scope lockouts.
- Live ClickHouse PII and secret leak scan remains `0` across server and browser events.

## Phase 7. Benchmarks and QA gate

Run the server's latency benchmark per the **benchmark-checklist** skill and verify the disabled telemetry fast path shows zero latency regression (within noise, under 10% p50 delta, zero errors). Run contract tests, typecheck, linter, and a diff scan confirming zero hardcoded PostHog tokens, project IDs, or credentials.

## Output

Write the final report with the **unslop** skill:

- **Goal and impact.** One sentence on what changed for callers and maintainers.
- **Round 1 and Round 2 ClickHouse table.** Live measured numbers from PostHog (`events`, distinct `$session_id`, distinct `$mcp_client_name`, `internal` bucket count, `p50` and `p95` ms, and `0` PII leaks), plus multichannel `$ai_generation` correlation counts when Fighter 6 ran.
- **Root causes fixed.** Each finding with the Round 1 measured failure, the patched file and line, and the Round 2 measured proof.
- **Benchmarks and gates.** Separated passed, failed, skipped, blocked, and unrun counts.
- **Next step.** A ready-to-run secret upload and live deploy checklist when the operator is ready to stream production traffic into PostHog.
