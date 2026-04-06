# testmind-hq

Tools for API-driven development and testing — from spec to test case, from editor to CI.

## Projects

| Repository | Description | Language |
|---|---|---|
| [caseforge](https://github.com/testmind-hq/caseforge) | AI-powered API test case generator from OpenAPI specs. Outputs Hurl, k6, Postman, and more — with OWASP coverage, risk-based testing, and MCP server support. | Go |
| [speculo](https://github.com/testmind-hq/speculo) | Self-hosted internal API documentation platform. Teams push OpenAPI specs; Speculo renders interactive docs via Scalar and exposes them to AI assistants through MCP. | TypeScript |
| [hurl-lsp](https://github.com/testmind-hq/hurl-lsp) | Language Server Protocol implementation for [Hurl](https://hurl.dev). Brings diagnostics, completions, formatting, and code lens to `.hurl` files in VSCode, Zed, and Helix. | Rust |
| [skills](https://github.com/testmind-hq/skills) | Claude Code skill definitions shared across projects — reusable agentic workflows for code review, subagent-driven development, and SDLC automation. | — |

## Philosophy

- **Spec-first** — OpenAPI is the source of truth for documentation, test generation, and mock environments.
- **AI-native** — every tool is designed to work with AI agents, not just humans, through MCP and structured outputs.
- **Composable** — tools integrate with each other: CaseForge reads specs from Speculo, runs tests as `.hurl` files, and is edited with `hurl-lsp`.

## License

Each repository carries its own license (Apache 2.0 or MIT). See individual repos for details.
