# Poteto War PostHog HogQL Forensics Queries

Run these queries through PostHog MCP (`execute-sql`) after calling `POST /__war/flush` on your local war server or after closing a live bot test window. Replace `<RUN_ID>`, `<R1_ID>`, `<R2_ID>`, `<WINDOW_START_UTC>`, and `<WINDOW_END_UTC>` with your actual run values. If your server tags war headers with a project prefix, replace `properties.war_run_id` and `properties.error_code` with your mapped property names.

## 1. Side-by-side Round 1 and Round 2 summary

```sql
SELECT
  properties.war_run_id AS run_id,
  count() AS total_events,
  uniqExact(properties.$session_id) AS distinct_sessions,
  uniqExactIf(properties.$mcp_client_name, isNotNull(properties.$mcp_client_name) AND properties.$mcp_client_name != '') AS distinct_clients,
  uniqExact(distinct_id) AS distinct_actors,
  countIf(properties.$mcp_is_error = 'true' OR properties.$mcp_is_error = 1) AS error_calls,
  round(100.0 * error_calls / total_events, 2) AS error_rate_pct,
  round(quantile(0.50)(toFloat64OrNull(toString(properties.$mcp_duration_ms))), 2) AS p50_ms,
  round(quantile(0.95)(toFloat64OrNull(toString(properties.$mcp_duration_ms))), 2) AS p95_ms,
  round(max(toFloat64OrNull(toString(properties.$mcp_duration_ms))), 2) AS max_ms
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id IN ('<R1_ID>', '<R2_ID>')
GROUP BY run_id
ORDER BY run_id ASC
```

## 2. Per-session client isolation check

```sql
SELECT
  properties.$mcp_client_name AS client_name,
  count() AS calls,
  uniqExact(properties.$session_id) AS sessions
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id = '<RUN_ID>'
GROUP BY client_name
ORDER BY calls DESC
```

## 3. Semantic error bucket breakdown

Confirm that unexpected `internal` errors drop to `0` in Round 2.

```sql
SELECT
  properties.$mcp_error_type AS error_type,
  properties.$mcp_error_status AS error_status,
  properties.error_code AS error_code,
  count() AS calls
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id = '<RUN_ID>'
  AND (properties.$mcp_is_error = 'true' OR properties.$mcp_is_error = 1)
GROUP BY error_type, error_status, error_code
ORDER BY calls DESC
```

## 4. Effective tool breakdown

Coalesces outer Code Mode or dispatcher wrappers into the inner tool name.

```sql
SELECT
  coalesce(nullIf(properties.$mcp_exec_tool_call_name, ''), properties.$mcp_tool_name) AS effective_tool,
  properties.$mcp_tool_name AS outer_tool,
  count() AS calls,
  countIf(properties.$mcp_is_error = 'true' OR properties.$mcp_is_error = 1) AS errors,
  round(quantile(0.50)(toFloat64OrNull(toString(properties.$mcp_duration_ms))), 2) AS p50_ms,
  round(quantile(0.95)(toFloat64OrNull(toString(properties.$mcp_duration_ms))), 2) AS p95_ms
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id = '<RUN_ID>'
GROUP BY effective_tool, outer_tool
ORDER BY calls DESC
LIMIT 25
```

## 5. Live ClickHouse PII and secret leak audit

Every column must return `0`. Replace sentinel strings with the synthetic values your swarm injected.

```sql
SELECT
  countIf(positionCaseInsensitive(toString(properties), 'test-pii@example.com') > 0) AS email_leaks,
  countIf(positionCaseInsensitive(toString(properties), '0x11112222') > 0) AS wallet_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'eyJhbGci') > 0) AS jwt_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'phc_') > 0) AS api_key_leaks,
  countIf(positionCaseInsensitive(toString(properties), '+15550100199') > 0) AS phone_leaks,
  countIf(positionCaseInsensitive(distinct_id, 'war-actor-') > 0) AS raw_actor_id_leaks
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id = '<RUN_ID>'
```

## 6. PostHog native MCP Analytics compatibility check

```sql
SELECT
  count() AS total,
  countIf(properties.$mcp_source = 'posthog_mcp_analytics') AS has_source,
  countIf(properties.$mcp_interface = 'mcp') AS has_interface,
  countIf(isNotNull(properties.$mcp_server_name) AND properties.$mcp_server_name != '') AS has_server_name,
  countIf(isNotNull(properties.$mcp_session_id) AND properties.$mcp_session_id != '') AS has_mcp_session_id,
  countIf(isNotNull(properties.$session_id) AND properties.$session_id != '') AS has_root_session_id
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.war_run_id = '<RUN_ID>'
```

## 7. UTC-window live bot and multichannel correlation

Correlates `$mcp_tool_call` and `$ai_generation` events captured during a live bot session over an exact ISO-8601 UTC window (`2026-01-15T18:00:00Z` format).

```sql
SELECT
  event,
  coalesce(nullIf(properties.surface, ''), nullIf(properties.$mcp_interface, ''), 'unknown') AS surface,
  coalesce(nullIf(properties.$mcp_exec_tool_call_name, ''), nullIf(properties.$mcp_tool_name, ''), properties.$ai_model, 'none') AS tool_or_model,
  coalesce(toString(properties.$mcp_is_error), toString(properties.$ai_is_error), 'false') AS is_error,
  coalesce(nullIf(properties.$mcp_error_type, ''), nullIf(properties.$ai_error, ''), 'none') AS error_type,
  count() AS events_count,
  round(quantile(0.50)(coalesce(
    toFloat64OrNull(toString(properties.$mcp_duration_ms)),
    toFloat64OrNull(toString(properties.$ai_latency)) * 1000.0
  )), 2) AS p50_ms,
  round(quantile(0.95)(coalesce(
    toFloat64OrNull(toString(properties.$mcp_duration_ms)),
    toFloat64OrNull(toString(properties.$ai_latency)) * 1000.0
  )), 2) AS p95_ms
FROM events
WHERE event IN ('$mcp_tool_call', '$ai_generation')
  AND timestamp >= parseDateTime64BestEffort('<WINDOW_START_UTC>')
  AND timestamp <= parseDateTime64BestEffort('<WINDOW_END_UTC>')
GROUP BY event, surface, tool_or_model, is_error, error_type
ORDER BY event ASC, events_count DESC
LIMIT 50
```

## 8. UTC-window silent memory-write failure detector

Finds memory write tool calls that errored or returned a soft failure during a live bot window, exposing cases where same-thread chat history hid a broken memory write. Adjust the `like` pattern to match your server's memory tool names.

```sql
SELECT
  timestamp,
  coalesce(nullIf(properties.surface, ''), nullIf(properties.$mcp_interface, ''), 'unknown') AS surface,
  coalesce(nullIf(properties.$mcp_exec_tool_call_name, ''), properties.$mcp_tool_name) AS effective_tool,
  properties.$mcp_is_error AS is_error,
  properties.$mcp_error_type AS error_type,
  properties.$mcp_error_status AS error_status,
  properties.$mcp_session_id AS mcp_session_id
FROM events
WHERE event = '$mcp_tool_call'
  AND timestamp >= parseDateTime64BestEffort('<WINDOW_START_UTC>')
  AND timestamp <= parseDateTime64BestEffort('<WINDOW_END_UTC>')
  AND positionCaseInsensitive(coalesce(properties.$mcp_exec_tool_call_name, properties.$mcp_tool_name, ''), 'memory') > 0
ORDER BY timestamp ASC
LIMIT 50
```

## 9. UTC-window server and browser PII leak audit

Verifies zero synthetic PII and secret leaks across both server events (`$mcp_tool_call`, `$ai_generation`) and browser events (`$pageview`, `$autocapture`, and custom frontend events) over a live multichannel window. Every leak column must return `0`.

```sql
SELECT
  event,
  count() AS total_events,
  countIf(positionCaseInsensitive(toString(properties), 'test-pii@example.com') > 0) AS email_leaks,
  countIf(positionCaseInsensitive(toString(properties), '0x11112222') > 0) AS wallet_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'eyJhbGci') > 0) AS jwt_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'phc_') > 0) AS api_key_leaks,
  countIf(positionCaseInsensitive(toString(properties), '+15550100199') > 0) AS phone_leaks,
  countIf(positionCaseInsensitive(distinct_id, 'war-actor-') > 0) AS raw_actor_id_leaks
FROM events
WHERE timestamp >= parseDateTime64BestEffort('<WINDOW_START_UTC>')
  AND timestamp <= parseDateTime64BestEffort('<WINDOW_END_UTC>')
GROUP BY event
ORDER BY total_events DESC
LIMIT 30
```
