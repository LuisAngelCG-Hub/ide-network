# Changelog

All notable releases of **IDE.Network** (Windows x64 native desktop client).

## v1.6.1
- **-60% Initial Prompt Token Overhead:** Intent-based tool routing and selective built-in Skills (`/security-audit`, `/rpa-workflow`).
- **Deterministic Rust Analysis Engines:**
  - `inspect_api_trace` & `rpa_extract_contract` for HAR/DevScope captures up to 64 MB (`POST` vs `PUT`, form-urlencoded, OTP/dynamic correlation).
  - `security_static_scan` for Chrome MV3 extensions, XSS/RCE sinks, CORS, and secret detection with masking.
  - `http_probe` for endpoint latency, CORS preflight, OWASP headers, and cookie flags.
  - `inspect_hashes_and_archives` for SHA-256 verification and `.zip` / `.crx` inspection.
- **Hardened Agent Convergence:** Bounded step budgets with automatic context relays and guaranteed final synthesis.
- **Installer (`windows-x64`):** `https://releases.ide.network/IDE.Network-v1.6.1.exe`
  - Size: `23,157,248` bytes
  - SHA-256: `8376b8fb38f8c8c1203969329c1c49a14a7d94caa4076f90d58138658f47f0a0`
