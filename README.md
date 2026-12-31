# Scavenger MCP & Supply-Chain Security Audit Action

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-v1.0.0-blue?logo=github)](https://github.com/marketplace/actions/scavenger-mcp-supply-chain-security-audit)
[![WhatAgentsBuy Rating](https://img.shields.io/badge/WhatAgentsBuy-A--%20Paid%20Review-brightgreen)](https://whatagentsbuy.com/p/leanup-dns-checked)
[![Glama MCP](https://img.shields.io/badge/Glama%20MCP-Healthy%20100%25-success)](https://glama.ai/mcp/connectors/org.leanupjs.api/scavenger-security-labs)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Audit your repository's `package.json` dependencies and `mcp.json` (`.mcp.json` / `.cursor/mcp.json` / `.vscode/mcp.json`) server URLs on every pull request or push using **[Scavenger Security Labs](https://security.leanupjs.org)**.

## What It Checks

- **npm Supply-Chain Risk (`/audit/package-supply-chain-check`)**: OSV.dev CVEs, `preinstall` / `install` / `postinstall` / `prepare` lifecycle hooks, deprecated package flags, and maintainer/metadata signals.
- **MCP Server Security (`/audit/mcp-server-check`)**: Live JSON-RPC `initialize` & `tools/list` probing, hidden-Unicode / prompt-injection tool-poisoning detection, SSRF posture, `.well-known` discovery validation, and TLS transport checks.
- **Zero-Config Free Tier Built-In**: When `api_key` is omitted, scans up to `max_free_deps` (default `5`) dependencies via OSV + npm registry and validates MCP transport posture out of the box, writing a clean Markdown report directly to **GitHub Step Summary**. Upgrade at **[security.leanupjs.org](https://security.leanupjs.org)** for unlimited full-repo dependency audits and deep live MCP tool-poisoning probes.

## Quick Start

### Free Tier (Zero Config)

```yaml
name: Supply-Chain & MCP Security Audit
on: [push, pull_request]

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: scavenger-osan/mcp-supply-chain-audit-action@v1
```

### Pro Tier (Full Repo + Live MCP Tool-Poisoning Gate)

```yaml
      - uses: scavenger-osan/mcp-supply-chain-audit-action@v1
        with:
          api_key: ${{ secrets.SCAVENGER_API_KEY }}
          fail_on_high: 'true'
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api_key` | `""` | Optional Scavenger Pro API key (`sk_sora_...`) from [security.leanupjs.org](https://security.leanupjs.org). |
| `api_base_url` | `https://scavenger-cloud.scavenger-security.workers.dev` | Scavenger Security Labs Edge API base URL (also compatible with `https://api.leanupjs.org`). |
| `package_json_path` | `package.json` | Path to `package.json`. |
| `mcp_json_path` | `mcp.json` | Path to `mcp.json` (auto-detects `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`). |
| `max_free_deps` | `5` | Max dependencies scanned when `api_key` is omitted. |
| `fail_on_high` | `false` | Fail the workflow step if any package or MCP server scores `>= 70`. |

## Outputs

| Output | Description |
| --- | --- |
| `packages_scanned` | Number of npm dependencies audited. |
| `mcp_servers_scanned` | Number of MCP endpoints audited. |
| `high_risk_count` | Number of findings with `risk_score >= 70`. |

## Pricing & Instant Pro Access

- **Free Tier**: Top 5 dependencies per workflow run + MCP transport check + interactive browser scanner (3 free live scans/day) at **[https://security.leanupjs.org](https://security.leanupjs.org)**.
- **Starter & Pro API Packs (Instant Stripe Key)**: **`$5` Starter** (250 scan credits + unmasked High-Star Expired Domain Radar) or **`$15` Pro** (1,000 scan credits + full-repo CI gate + Radar API) — Stripe issues your `sk_sora_...` key **automatically on redirect**.
- **Autonomous Agents (`x402` & Remote MCP)**: Zero-signup pay-per-call (`$0.01–$0.05/call`) via HTTP `x402` Base USDC & Streamable HTTP MCP at **[https://security.leanupjs.org](https://security.leanupjs.org)**.

## License

MIT
