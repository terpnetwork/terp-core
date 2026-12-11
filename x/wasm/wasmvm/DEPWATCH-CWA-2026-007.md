# depwatch: plan the CWA-2026-007 port on wasmvm

Status: patch_needed. go.mod requires wasmvm v3.0.7. The VERSION file says fork 4.1.0. Upstream patched line for v3 is v3.0.10.

This draft does not bump the module and does not replace the fold. Port the fix onto x/wasm/wasmvm after the changelog and the diff.

Session folder: x/wasm/wasmvm. `python3 -m depwatch spawn --run terp-wasmvm` from crates/depwatch. It does not push.

