# markdown

Markdown subset to HTML: h1/h2/list/paragraph. Reference example for real projects — copy and adapt.

Run: `zepa run main.zp` (from this folder). Expected: one JSON line with `"example": "markdown"`, asserts pass.

Limitations: Subset only; no inline bold/link parsing, no HTML escaping yet. Verified locally on Zepa v2.14.0 (2026-12-31); not CI-proven in this repo yet.
