# zepa-samples

Real-world sample projects for the [Zepa programming language](https://github.com/hidecard/zepa), maintained under the ZepaLang-Dev organization.

> Status (2026-12-31): verified locally against **Zepa v2.14.0** (the current Latest release) — every sample below passes `zepa check` on its project folder and `zepa run main.zp` from its own folder. Not yet CI-proven in this repo. Limitations are stated per sample — no fake claims. `self_hosted=false`; B4 is partial (Linux+Windows only), not certified.

## Get Zepa v2.14.0

Download Linux or Windows binaries from the [v2.14.0 release](https://github.com/hidecard/zepa/releases/tag/v2.14.0) (macOS binaries are still pending), put `zepa` on your `PATH`, then:

```bash
cd examples/todo-cli
zepa check .
zepa run main.zp
```

Docs: <https://zepalang-dev.github.io/Zepa-Docs/> · Package registry: 79 packages live (`zepa search <query>`), including `web` 0.2.0.

## Samples

| Sample | What it shows | Known limitations |
|---|---|---|
| [examples/todo-cli](examples/todo-cli/) | CLI todo app, JSON file persistence (`write_text`/`read_text`/`from_json`) | Fixed demo flow: v2.14.0 has no `system_args` builtin and the CLI rejects extra arguments, so no argv command parsing yet |
| [examples/json-api](examples/json-api/) | JSON API router contract (`route(method, path, body)`, 200/201/400/404/405) | Contract-level, no socket: `http_serve` is on master for v2.15 and is **not** in v2.14.0 |
| [examples/sqlite-crud](examples/sqlite-crud/) | SQLite CRUD as parameterized query specs + DTO, `[database]` sqlite manifest | Zepa code does not execute SQL; execution is adapter-owned. `zepa db plan` needs a Zepa Web project manifest, so it does not apply to this sample |
| [examples/agent-starter](examples/agent-starter/) | Agent tool contract, resource-scoped deny-by-default permissions, audit log | Reference implementation, not runtime enforcement: code that skips the SDK check can still call builtins directly (see [docs/AGENT_SDK_EN.md](docs/AGENT_SDK_EN.md)) |
| [examples/config-parser](examples/config-parser/) | `key=value` config parsing, defaults, error list, JSON output | Input lines are in-code data, not read/split from a real file |
| [examples/markdown](examples/markdown/) | Markdown subset (h1/h2/list/paragraph) to HTML | Subset only: no inline bold/link parsing, no HTML escaping |
| [examples/multi-module](examples/multi-module/) | Splitting a program across `util.zp` / `report.zp` modules | Uses legacy `use "file.zp"` imports (shared global scope, modules beside `main.zp`); explicit `module`/`import ... as ...` needs a `[module]` manifest section |
| [examples/static-server](examples/static-server/) | Static-file serving contract: routing, content types, path-traversal rejection | Contract only, no socket (same `http_serve` v2.15 boundary as json-api) |
| [examples/python-bridge](examples/python-bridge/) | Calling Python via `process_run` with JSON in/out ([docs/PYTHON_BRIDGE_EN.md](docs/PYTHON_BRIDGE_EN.md)) | Interim file-JSON pattern: no stdin bridge, timeout kill, or env allowlist yet; needs `python3` on PATH |

Each sample: `zepa.toml` + `main.zp` + `README.md` (run instructions + limitations).

## Roadmap

- CLI todo → full argv flow (needs an argv surface in the runtime)
- JSON API / static server → real HTTP sample once `http_serve` ships (v2.15)
- SQLite CRUD → real execution sample
- Agent SDK → native permission enforcement in builtins

## License

MIT — see [LICENSE](LICENSE).
