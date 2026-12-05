# Self-Healing CI/CD Scenario Using MCP

Demonstrates a **Model Context Protocol (MCP)** tool server enabling AI troubleshooting agents to diagnose runner/pipeline failures (e.g., disk full on self-hosted agents) and run safe non-destructive healing actions while enforcing human approval for code/infra changes.

![Architecture & Pipeline Flow](./docs/architecture-pipeline-flow.svg)

## Run Locally
```powershell
node mcp-server.js
node tests/test-mcp-heal.js
```

- [High-Level Design (HLD)](./docs/HLD.md)
- [Low-Level Design (LLD)](./docs/LLD.md)
