# Requirements: axum-server

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2).

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| axum-server | T2 | axum server utilities (shutdown, CORS, request id, health, middleware), not latency-critical | MS-7 (no distributed binary), MS-12 (no telemetry) |
