# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## reactfooder

Critical matches: 3 → 0. Remaining counts: {"LOW": 15, "HIGH": 48, "MODERATE": 55}.
Updates: cross-spawn, websocket-driver, axios.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "reactfooder",   "manifest_sha256": "da63152a97b792694800fba39a231b21e4dbbe7eaa57b34c0a9059667c0bd1b9",   "lock_sha256": "40736c35d2227b00488869969e33fec2104d675ea0ae211d1e2076a6fb5f480e",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
