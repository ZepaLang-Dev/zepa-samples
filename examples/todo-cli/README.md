# todo-cli sample

Run: `zepa run main.zp` (from this folder) — writes/reads `todos.json` in cwd,
prints deterministic JSON summary. Limitations: fixed demo flow — Zepa
v2.14.0 has no `system_args` builtin and the CLI rejects extra arguments,
so argv command parsing is not possible yet. Verified locally on
v2.14.0 (2026-12-31); not CI-proven in this repo yet.
