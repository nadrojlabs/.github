# Nadroj Labs

**Independent software lab building practical, local-first developer tools for the AI coding era.**

[nadroj.dev](https://nadroj.dev) · [Homebrew Tap](https://github.com/nadrojlabs/homebrew-tap)

---

## Shipped Software

| Tool | What it does | Install (macOS Homebrew) | Links |
| :--- | :--- | :--- | :--- |
| **[CallBluff](https://github.com/nadrojlabs/callbluff)** | Deterministic Rust + Tree-sitter anti-cheat that stops AI coding agents from faking green tests (`15-35ms`, zero LLM cost) | `brew install nadrojlabs/tap/callbluff && callbluff setup` | [callbluff.dev](https://callbluff.dev) · [All 10 Rules](https://callbluff.dev/rules) |
| **[SameKit](https://github.com/nadrojlabs/samekit)** | Two-way sync for AI coding skills, global rules, and MCP servers across Antigravity, Claude Code, Cursor, Codex CLI, and Gemini CLI | `brew install nadrojlabs/tap/samekit` | [samekit.dev](https://samekit.dev) · [Config Paths](https://samekit.dev/guides/ai-harness-config-paths) |

Both tools ship prebuilt native binaries for **macOS, Linux, and Windows**, require zero Node/Python/Rust toolchains to install, and are **MIT open source**.

---

## How We Build

- **Local-first and transparent:** Zero telemetry, zero hidden background uploads, and clear previews before touching config files.
- **Native speed:** Written in Rust with minimal footprints (3.7 MB native SwiftUI menu bar app on macOS for SameKit; 15-35 ms AST checks for CallBluff).
- **Real developer friction:** Built directly from everyday problems writing software with AI coding agents across work and personal machines.
