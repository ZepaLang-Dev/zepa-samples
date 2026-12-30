# static-server

Static file contract: routing, content types, traversal rejection. Reference example for real projects — copy and adapt.

Run: `zepa run main.zp` (from this folder). Expected: one JSON line with `"example": "static-server"`, asserts pass.

Limitations: Contract only, no socket; host adapter owns HTTP. Verified locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
