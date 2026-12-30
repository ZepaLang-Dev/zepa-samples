# python-bridge

Call Python from Zepa with `process_run`: JSON file in, JSON on stdout out. The helper is [`../../python-bridge/tools/analyze.py`](../../python-bridge/tools/analyze.py) (stdlib only).

Run: `zepa run main.zp` (from this folder; needs `python3` on PATH). Expected: one JSON line with `"example": "python-bridge"` and `"count": 2`, asserts pass. Writes `input.json` in this folder.

Limitations: interim pattern — no stdin bridge, timeout kill, env allowlist, or size caps yet; see [../../docs/PYTHON_BRIDGE_EN.md](../../docs/PYTHON_BRIDGE_EN.md). Verified locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
