# depwatch: plan the CWA-2026-007 port on x/wasm

Status: patch_needed. The folded wasmd tree has no semver. Upstream names v0.70.6 on the 0.70 line.

This draft does not patch x/wasm. The port is a changelog and diff against this fold, then a later commit on this branch. Do not replace the fold with an upstream tag.

Session folder: x/wasm. From crates/depwatch, `python3 -m depwatch spawn --run terp-wasm` runs the configured command there. It does not push.

