# 🧠 TestMind HQ

> **AI-Native API Testing Infrastructure** — from spec to assertion, automatically.

TestMind HQ is an open organization building the next generation of intelligent API testing tooling. We believe test case generation, maintenance, and execution should be a solved problem — driven by AI, grounded in standards, and integrated seamlessly into developer workflows.

---

## 🗂 Projects

### [CaseForge](https://github.com/testmind-hq/caseforge)

**AI-driven API test case generation engine.**

CaseForge is the core of the TestMind platform — a standalone service that ingests OpenAPI / Swagger specifications and produces structured, runnable test cases automatically. Powered by LLM reasoning and a multi-agent pipeline, it goes beyond happy-path coverage to generate edge cases, boundary conditions, auth scenarios, and chained request flows.

**Highlights:**

- 📄 **Spec-first** — accepts OpenAPI 3.x / Swagger 2.0 as input
- 🤖 **Agent-driven generation** — multi-agent architecture for planning, drafting, and validating test cases
- 🔗 **Output formats** — generates `.hurl` files, JSON test suites, and structured reports
- 🧩 **MCP-compatible** — exposes generation capabilities as MCP tools for integration with AI coding environments
- ⚙️ **Written in Go** — high-performance, single-binary deployment

---

### [hurl-lsp](https://github.com/testmind-hq/hurl-lsp)

**Language Server Protocol implementation for `.hurl` files.**

`hurl-lsp` brings first-class editor support to [Hurl](https://hurl.dev) — the plain-text HTTP testing format. It implements the LSP specification to provide a rich authoring experience for `.hurl` files across any LSP-compatible editor (VS Code, Neovim, Zed, etc.).

**Features:**

- ✅ **Syntax diagnostics** — real-time error detection and validation
- 💡 **Completion** — HTTP methods, headers, assert predicates, and capture expressions
- 🔍 **Hover documentation** — inline docs for Hurl syntax elements
- 🏷 **Symbol outline** — navigate request entries in large `.hurl` files
- 🔄 **Format on save** — powered by `hurlfmt`
- ⚡ **Written in Rust** — low-latency, memory-safe, embeddable server

---

## 🏗 Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   TestMind Platform                  │
│                                                     │
│   ┌─────────────┐         ┌──────────────────────┐  │
│   │  CaseForge  │ ──────► │  .hurl Test Suites   │  │
│   │  (AI Agent) │         │  JSON Reports        │  │
│   └─────────────┘         └──────────────────────┘  │
│          ▲                          │                │
│          │ OpenAPI Spec             │ hurl files     │
│          │                         ▼                │
│   ┌──────┴──────┐         ┌──────────────────────┐  │
│   │   Speculo   │         │      hurl-lsp        │  │
│   │  (API Docs) │         │   (Editor Support)   │  │
│   └─────────────┘         └──────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 🚀 Getting Started

Each project has its own setup guide. Start here:

| Project | Language | Status | Docs |
|---------|----------|--------|------|
| [caseforge](https://github.com/testmind-hq/caseforge) | Go | 🚧 Active Development | [README](https://github.com/testmind-hq/caseforge#readme) |
| [hurl-lsp](https://github.com/testmind-hq/hurl-lsp) | Rust | 🚧 Active Development | [README](https://github.com/testmind-hq/hurl-lsp#readme) |

---

## 🤝 Contributing

We welcome contributions across all repositories. Please check the individual project READMEs for contribution guidelines, coding standards, and issue trackers.

- 🐛 Found a bug? Open an issue in the relevant repo.
- 💬 Have a question? Start a Discussion.
- 🔧 Want to contribute? Check the `good first issue` labels.

---

## 📄 License

Projects in this organization are licensed under either the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), as noted in each individual repository.

---

<p align="center">
  Built with ☕ and too many <code>.hurl</code> files.
</p>
