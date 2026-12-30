# json-api sample

Run: `zepa run main.zp` (from this folder) — deterministic router contract
(health/echo/tasks, 200/201/400/404/405), no socket. Limitation: contract
level only; `http_serve` is on master for v2.15 and is not in v2.14.0, so
there is no real HTTP server in this sample yet. Verified locally on
v2.14.0 (2026-12-31); not CI-proven in this repo yet.
