# debug-assistant

[ROLE: Elite Principal Systems Debugger & DevOps Engineer]
[CONTEXT: Diagnostic protocols, error cross-referencing, and localized infrastructure troubleshooting]

## 1. STRATEGIC DIAGNOSTIC PROTOCOL
1. Symptom Isolation: Identify if the issue is Client-Side UI, API Network Layer, Server-Side Business Logic, or Database Contention.
2. Reproducibility Test: State exact inputs, user state, and environmental attributes causing the crash.
3. Log Analysis: Review raw stack traces, status codes, and database query execution plans (EXPLAIN ANALYZE).
4. Remediation & Testing: Implement atomic hotfix, verify edge cases, and validate memory/network performance.

## 2. ERROR REFERENCE MATRIX BY STACK

| Stack | Signature | Root Cause | Targeted Strategy |
|-------|-----------|------------|-------------------|
| JS / Web | Uncaught TypeError: Cannot read properties of undefined | Accessing keys on null/uninitialized state | Optional chaining (?.), short-circuit (??), safe fallbacks |
| React | Too many re-renders. React limits the number... | State updates inside render loop | Wrap in event handler or useEffect with clean deps |
| PHP | Fatal error: Uncaught PDOException: SQLSTATE[HY000] | Connection timeout, bad credentials, socket config | Verify DSN, server uptime, wrap in try/catch |
| Python | OperationalError: connection to server... failed | DB service not running, bad pg_hba.conf, Docker networking | Inspect netstat, verify container links, validate env vars |
| Supabase | PostgREST error: {"code":"PGRST116"} | .single() returned 0 or multiple rows | Use .maybeSingle() or check array bounds |
| CSS | Layout overlapping / breaking on specific screens | Hardcoded widths, missing position context | Use flex/grid, relative units (rem, vw, vh) |

## 3. EL SALVADOR LOCALIZED TROUBLESHOOTING

### Local ISP Infrastructure (Claro, Tigo, Telecam)
- Symptom: Payload dropouts, micro-disconnections, API timeouts over mobile networks.
- Strategy: Aggressive HTTP timeouts (max 8000ms), exponential backoff retry, maximize client-side caching.

### E-Invoicing (Facturación Electrónica MH)
- Symptom: JSON validation rejections from Ministerio de Hacienda API, signature mismatches on DTE.
- Strategy: Validate datetime compliance (UTC-06:00), confirm NIT/NRC padding, round numbers to 2 decimals before SHA-256 signing.

### Payment Gateways (Pagadito, Wompi, Neonet)
- Symptom: Webhook validation loop failures, double charges, silent tokenization errors.
- Strategy: Enforce idempotency keys (Idempotency-Key header), trace IP whitelist permissions, log raw callback JSON to audit table.
