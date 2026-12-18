---
name: poteto-war
description: "Use for \"poteto war\", \"/poteto-war\", \"adversarial MCP war\", \"swarm test my MCP\", or \"closed-loop PostHog MCP testing\". Runs a parallel adversarial fighter swarm against a PostHog-instrumented local MCP server, audits live ClickHouse `$mcp_tool_call` traces via the PostHog MCP, fixes discovered root causes in disjoint parallel tracks, and proves the before/after delta in Round 2."
disable-model-invocation: true
metadata:
  author: tcxcx
  version: "1.0.0"
  argument-hint: "<mcp-server-path-or-url>"
---

# Poteto War

PostHog MCP Analytics observes traffic that hits your server, but does not attack it. Adversarial review breaks code, but does not verify live telemetry or close the fix loop. Poteto War connects both into one repeatable local battle loop: wire native PostHog `$mcp_tool_call` telemetry, unleash a parallel fighter swarm against a live local server, query ClickHouse traces back out through the PostHog MCP, fix every root cause, and prove the delta in Round 2 before real users or external agents touch production.

## Start

Open a todolist with these phases before writing code:

1. Baseline PostHog MCP project and server dispatch seams.
2. Wire native `$mcp_tool_call` telemetry and verify live HTTP `200` ingestion.
3. Boot isolated local war harness with per-fighter actors and IP isolation.
4. Run Round 1 parallel adversarial fighter swarm.
5. Query live PostHog ClickHouse traces and run the PII/secret leak scan.
6. Fix discovered root causes in disjoint parallel tracks with dual-control tests.
7. Run Round 2 re-assault, prove the live ClickHouse delta, and pass benchmarks and QA gates.

## Phase 1: Baseline and PostHog `$mcp_tool_call` wiring

Confirm the active PostHog project via the PostHog MCP (`project-get`) and query the existing `$mcp_tool_call` baseline via `execute-sql`. Never assume a local `.env` token matches the authenticated PostHog project; check the project's live ingestion host (`https://us.i.posthog.com` or EU equivalent) and pass the write-only project token strictly via in-memory environment variables. Never hardcode or commit project tokens.

Wire telemetry into the server's real tool dispatch and HTTP ingress choke points (including `400`, `413`, `429`, and `503` rejections that fail before tool dispatch). Never let a test harness spoof `$mcp_tool_call` events on behalf of the server.

Follow these non-negotiable capture invariants:

- **Use `api_key`, never `api_token`.** PostHog's `/capture/` endpoint rejects `api_token` with HTTP `401`. Send one live smoke event and assert HTTP `200 {"status":"Ok"}` before starting the swarm per the **principle-prove-it-works** skill.
- **Match native PostHog MCP Analytics schema.** Emit event `$mcp_tool_call` with `$mcp_source: "posthog_mcp_analytics"`, `$mcp_interface: "mcp"`, `$mcp_server_name`, `$mcp_session_id`, `$session_id`, `$mcp_tool_name`, `$mcp_exec_tool_call_name` (inner tool attribution for Code Mode or dispatch wrappers), `$mcp_duration_ms`, `$mcp_is_error`, `$mcp_error_type`, `$mcp_error_status`, `$mcp_error_message`, `$mcp_client_name`, `$mcp_client_version`, and `$mcp_protocol_version`.
- **Use all eight semantic `$mcp_error_type` buckets.** Classify errors into `internal`, `validation`, `api_4xx`, `api_5xx`, `permission`, `timeout`, `rate_limited`, or `missing_context`. Reserve `internal` strictly for real server faults so schema errors, sandbox denials, unknown tools, and out-of-toolset blocks never pollute `internal`.
- **Isolate per-session client metadata.** Store `$mcp_client_name` and `$mcp_client_version` in a bounded `Map` keyed by session ID instead of mutating fields on a cached server instance per the **principle-separate-before-serializing-shared-state** skill.
- **Zero PII and zero latency regression.** Never attach raw `$mcp_parameters` or `$mcp_response` payloads carrying customer data. Scrub JWTs, Bearer tokens, API keys, emails, wallet addresses, and phone numbers from `$mcp_error_message` and clip at 512 characters. Derive an opaque non-reversible `distinct_id`. Return on a single boolean branch with zero `fetch` calls when disabled, and schedule enabled captures off the critical path (`ctx.waitUntil` or detached promise with `AbortSignal.timeout(2500)` and a `flush()` helper for shutdown).
- **Validate war run headers strictly.** Accept optional `x-war-run-id`, `x-war-suite`, and `x-war-fighter` headers (or project-prefixed equivalents) only when they match `/^[a-zA-Z0-9._-]{1,64}$/`.

## Phase 2: Isolated local war harness

Mount the real MCP HTTP handler and any framework router wrapper on `127.0.0.1` against realistic in-memory backend stubs, deterministic counting rate-limit bindings, and the real code-execution sandbox. Keep the throwaway harness outside committed product code (for example in a scratch directory).

Expose four local control endpoints:

- `GET /__war/health`: reports port, routes, and whether PostHog telemetry is active.
- `GET /__war/tokens?actor=<id>`: mints fresh scoped credentials per fighter (`read_write`, `read_only`, restricted toolset, personal vs team) so concurrent fighters never collide on actor rate limits.
- `GET /__war/stats`: tracks `backendFetchCount`, `executeBatchCount`, `singleExecuteCount`, `rateLimitHits`, `posthogDispatchedCount`, `posthogOkCount`, and `posthogErrorCount`.
- `POST /__war/flush` and `POST /__war/reset`: flushes pending telemetry captures and resets counters between rounds.

## Phase 3: Round 1 parallel adversarial swarm

Generate a unique run tag (`<project>-war-r1-<yyyymmdd>`). Spawn five read-only fighter subagents concurrently via the **swarm** skill. Give each fighter its own actor suffix, unique connecting IP header, unique `clientInfo.name`, and explicit instructions not to modify repository files during Round 1.

1. **Fighter 1 (Scope, Auth, and Read-Only Breacher).** Audits `tools/list` count, token budget, and annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`). Verifies `?read_only=true` and read-only JWTs hide write tools and block direct writes, read-only executors block mutations and external I/O, HITL approval tools cannot self-execute, toolset filters reject unknown values with HTTP `400`, query credentials fail closed, and multi-tenant scopes stay isolated.
2. **Fighter 2 (Input, Unicode, Malformed JSON, and Schema Fuzzer).** Posts malformed JSON, empty bodies, and truncated UTF-8 to every router (asserting HTTP `400` JSON-RPC `-32700` Parse error, never `-32600` or `500`). Fuzzes unknown/typo keys (`glob:`), prototype-pollution keys (`__proto__`, `constructor`), oversized decoded strings (>64 KB single, >128 KB total) and HTTP bodies (`413`), lone high surrogates, null bytes, and nesting depth boundaries across server and client harness layers (`backendFetchCount` delta must be `0`). Audits every advertised tool schema for `type: "object"`, `additionalProperties: false`, zero root `anyOf`/`oneOf`, and zero `$schema` leaks.
3. **Fighter 3 (Burst Rate-Limit and Loop-Breaker Assassin).** Fires concurrent bursts past standard and sensitive quotas (asserting HTTP `429`, `Retry-After`, `RateLimit-*`, and JSON-RPC `-32029`). Tests `X-Forwarded-For` spoofing against the canonical client IP header. Tests JSON-RPC batch size limits against quota unit accounting. Tests identical-success loop breaking (`LOOP_DETECTED` after 3 consecutive identical succeeding calls both inside scripts AND across separate HTTP turns sharing a `Mcp-Session-Id`) alongside advancing-state polling (zero false positives).
4. **Fighter 4 (Sandbox Escape, Timeout, and Payload-Cap Specialist).** Attacks environment variables, filesystem imports, prototype constructor chains, and outbound networking inside code-execution sandboxes. Fires concurrent infinite loops (`while (true) {}`) and verifies hard timeout backstops, immediate benign recovery, and zero orphaned child processes. Verifies `Promise.all` batch coalescing into one batch call. Triggers an oversized tool payload with `_internalMeta` and `_debug` fields and verifies the 32 KB response cap and recursive boilerplate stripping.
5. **Fighter 5 (Domain Workflow, Contextual Links, and Anti-Leak Red-Teamer).** Executes realistic read/write domain workflows and checks status-aware links and outputs. Injects synthetic PII and secrets (emails, wallet addresses, JWTs, API keys, phone numbers) into validation error paths to test scrubbing. Red-teams user-facing reply sanitizers for dangling prepositions after stripped URLs, leaked internal tool names, raw error codes, infrastructure jargon, and prompt injections.

## Phase 4: Live PostHog ClickHouse forensics

Call `POST /__war/flush`, wait briefly for ClickHouse indexing, and delegate live trace queries to a PostHog MCP subagent (keeping raw payloads out of the main thread per the **principle-guard-the-context-window** skill). Run the ready-to-use HogQL templates in `./references/hogql-queries.md` across three checks against the target run ID:

1. **Run summary and latency:** count total `$mcp_tool_call` events, distinct `$session_id`, distinct `$mcp_client_name`, error count, error rate, and `quantile(0.50)` / `quantile(0.95)` / `max` of `toFloat64OrNull(properties.$mcp_duration_ms)`.
2. **Error bucket and tool audit:** group by `coalesce(properties.$mcp_exec_tool_call_name, properties.$mcp_tool_name)`, `properties.$mcp_error_type`, `properties.$mcp_error_status`, and `properties.bu_error_code` (or project error code property). Flag every unexpected `internal` error, missing router capture, or clobbered `$mcp_client_name`.
3. **Live ClickHouse PII and secret leak scan:** scan all stringified properties for every synthetic secret, email, address, phone number, JWT prefix, and raw actor ID used by the swarm. Any non-zero count is a release blocker.

Also invoke PostHog's native `mcp-analytics-sessions-list` to verify the `/mcp-analytics` dashboard parses the sessions without custom mapping.

## Phase 5: Disjoint parallel root-cause fixes

Merge findings that share a root cause per the **principle-fix-root-causes** skill. Partition fixes into strictly disjoint package or directory scopes and spawn parallel fixers. Lock every defect into deterministic unit and contract tests with dual controls (a known-good case and an intentionally-broken case) per the **principle-encode-lessons-in-structure** skill and the **principle-test-behavior-not-implementation** skill. Run the **no-comments** skill before review.

## Phase 6: Round 2 re-assault and live ClickHouse proof

Restart the local war server with the patched code, reset stats, and re-run all five fighters under `<project>-war-r2-<yyyymmdd>`. Flush telemetry, stop the local daemon cleanly, and re-query PostHog ClickHouse for a side-by-side **Round 1 vs Round 2** comparison:

- Every Round 1 fighter failure flipped from `FAIL` to `PASS`.
- Every fighter appears with its own isolated `$mcp_client_name`.
- Unexpected `internal` catch-all error count dropped to `0`.
- Live ClickHouse PII and secret leak scan remains `0`.

## Phase 7: Benchmarks and QA gate

Run the server's latency benchmark per the **benchmark-checklist** skill and verify the disabled telemetry fast path shows zero latency regression (within noise, under 10% p50 delta, zero errors). Run contract tests, typecheck, linter, and a diff scan confirming zero hardcoded PostHog tokens or credentials.

## Output

Write the final report with the **unslop** skill:

- **Goal and impact.** One sentence on what changed for callers and maintainers.
- **Round 1 vs Round 2 ClickHouse table.** Live measured numbers from PostHog (`events`, `distinct $session_id`, `distinct $mcp_client_name`, `internal` bucket count, `p50` / `p95` ms, `0` PII leaks) plus the direct PostHog `/mcp-analytics` URL.
- **Root causes fixed.** Each finding with Round 1 measured failure, file and line patched, and Round 2 measured proof.
- **Benchmarks and gates.** Separated passed, failed, skipped, blocked, and unrun counts.
- **Next step.** Ready-to-run secret upload and live deploy checklist when the operator is ready to stream production traffic into PostHog.
