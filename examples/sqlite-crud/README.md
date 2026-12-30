# sqlite-crud sample

Run: `zepa run main.zp` (from this folder) — parameterized CRUD specs + DTO;
`zepa check .` validates the `[database]` sqlite manifest. Limitations:
request-time SQL execution is adapter-owned; this sample does not execute
SQL from Zepa code, and `zepa db plan` (which expects a Zepa Web project
manifest with routes + `.zp` migrations) does not apply here. Verified
locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
