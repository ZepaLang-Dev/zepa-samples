# multi-module

Split a program across `util.zp` / `report.zp` modules. Reference example for real projects — copy and adapt.

Run: `zepa run main.zp` (from this folder). Expected: one JSON line with `"example": "multi-module"`, asserts pass.

Limitations: uses legacy `use "file.zp"` imports — inlining, shared global scope, modules must sit beside `main.zp`. The explicit `module` / `import ... as ...` form needs a `[module]` section in `zepa.toml`. Verified locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
