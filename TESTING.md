# Testing & Verification Report — ZERO IDE v1.0.0

Every release of **ZERO IDE** is validated against an automated **Jest** test suite covering agent execution, security boundaries, diagnostics, authentication, and binary packaging.

## Automated Test Suite Summary

- **Total Test Suites:** 33
- **Total Passing Tests:** 490
- **Build Verification:** Webpack 5 production bundle + Electron Builder Windows x64 (`Setup` & `Portable`)

### Verified Subsystems

| Subsystem | What Is Tested |
| :--- | :--- |
| **Workspace Diagnostics** | Closed-file scanning across subdirectories, dot-folder & `node_modules` exclusion, JS V8 parser syntax checks, JSON validation, Dart LSP `Content-Length` packet framing, and `MarkerStore` open/closed marker sync. |
| **Autonomous Agent & Verification Gate** | `AgentLoop` read-loop protection, post-edit cache invalidation, mandatory `get_problems` verification gate, execution-plan binding, and degenerate loop detection. |
| **Security & Guardrails** | Path traversal root isolation (`#isInsideRoot`), command approval gating, pre-turn `.zero-backups` rollback, and `DOMPurify` HTML sanitization. |
| **Goose CLI Bridge** | Windows binary resolution (bundled `resources/bin/goose.exe` + fallback), provider environment mapping (`OmniRoute`, `Ollama`, `OpenAI`, `Anthropic`, `Google`), token-level `stream-json` reassembly, and intent-only stall recovery. |
| **Auth & Session Sync** | Persistent desktop session storage, remote sign-out sync, and website loopback handshake. |
| **Provider Reliability** | API key scoping, retry/fallback behavior, and malformed response guards. |

> **Scope Note:** These tests verify ZERO IDE's runtime modules, bridges, and guardrails under automated Jest/Node VM harnesses alongside manual smoke tests of the packaged Windows `.exe`.
