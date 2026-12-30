# config-parser

key=value config parsing, defaults, error list, JSON output. Reference example for real projects — copy and adapt.

Run: `zepa run main.zp` (from this folder). Expected: one JSON line with `"example": "config-parser"`, asserts pass.

Limitations: Lines are data; real file line-splitting needs a proven split surface. Verified locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
