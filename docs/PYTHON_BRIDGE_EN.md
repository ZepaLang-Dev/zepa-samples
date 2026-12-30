# Python Bridge
Release line: v2.14.0 (current Latest, Linux+Windows binaries; macOS pending)
## 1. Status
Phase 1 design, updated 2026-12-31; interim pattern uses process_run + JSON files and is verified on v2.14.0 (examples/python-bridge). No python.run builtin yet; self_hosted=false.
## 2. Contract
Input/output JSON only. Result {status,success,stdout,stderr}; future python_run(script,input,timeout_ms,env_allowlist,cwd) adds stdin, timeout kill, caps.
## 3. Safety
Default deny process permission; env allowlist; cwd inside project; no shell; argv array; timeout; size caps; stderr captured not inherited.
## 4. Typed adapter
JSON schema -> Zepa wrapper types + validation; generated code checked in, deterministic.
## 5. Library adapters
Process/service adapters for data/AI libs first, no full binding, no ML ecosystem claim.
## 6. Errors
Non-zero, timeout, invalid JSON, missing python are distinct diagnostics; retry only idempotent.
