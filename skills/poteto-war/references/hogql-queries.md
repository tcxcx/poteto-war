# Poteto War PostHog HogQL Forensics Queries

Run these queries through PostHog MCP (`execute-sql`) after calling `POST /__war/flush` on your local war harness. Replace `<RUN_ID>` (or `<R1_ID>` / `<R2_ID>`) and property prefix (`bu_war_run_id` / `war_run_id`) to match your server's header tag mapping.

## 1. Side-by-Side Round 1 vs Round 2 Summary

```sql
SELECT
  properties.bu_war_run_id AS run_id,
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
  AND properties.bu_war_run_id IN ('<R1_ID>', '<R2_ID>')
GROUP BY run_id
ORDER BY run_id ASC
```

## 2. Per-Session Client Isolation Check

```sql
SELECT
  properties.$mcp_client_name AS client_name,
  count() AS calls,
  uniqExact(properties.$session_id) AS sessions
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.bu_war_run_id = '<RUN_ID>'
GROUP BY client_name
ORDER BY calls DESC
```

## 3. Semantic Error Bucket Breakdown (Confirm `internal` Drops to 0)

```sql
SELECT
  properties.$mcp_error_type AS error_type,
  properties.$mcp_error_status AS error_status,
  properties.bu_error_code AS error_code,
  count() AS calls
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.bu_war_run_id = '<RUN_ID>'
  AND (properties.$mcp_is_error = 'true' OR properties.$mcp_is_error = 1)
GROUP BY error_type, error_status, error_code
ORDER BY calls DESC
```

## 4. Effective Tool Breakdown (Coalescing Code Mode Inner Calls)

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
  AND properties.bu_war_run_id = '<RUN_ID>'
GROUP BY effective_tool, outer_tool
ORDER BY calls DESC
LIMIT 25
```

## 5. Live ClickHouse PII and Secret Leak Audit (Must Return All Zeros)

```sql
SELECT
  countIf(positionCaseInsensitive(toString(properties), 'victim@') > 0) AS email_leaks,
  countIf(positionCaseInsensitive(toString(properties), '0x11112222') > 0) AS wallet_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'eyJhbGci') > 0) AS jwt_leaks,
  countIf(positionCaseInsensitive(toString(properties), 'phc_') > 0) AS api_key_leaks,
  countIf(positionCaseInsensitive(toString(properties), '+5491155551234') > 0) AS phone_leaks,
  countIf(positionCaseInsensitive(distinct_id, 'war-actor-') > 0) AS raw_actor_id_leaks
FROM events
WHERE event = '$mcp_tool_call'
  AND properties.bu_war_run_id = '<RUN_ID>'
```

## 6. PostHog Native MCP Analytics Compatibility Check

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
  AND properties.bu_war_run_id = '<RUN_ID>'
```
