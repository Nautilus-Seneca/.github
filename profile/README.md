![Nautilus Labs: Frontier models for financial markets](../assets/hero.svg)

Nautilus Labs is a frontier AI research lab developing specialized models for probabilistic financial forecasting. Through **Seneca**, our proprietary research and production platform, we build, train, validate, and deploy market-specific frontier models across financial asset classes.

[Website](https://www.nautilus.finance/) · [Request Early Access](https://nautilus.finance/apply) · [Developer Community](https://github.com/orgs/Nautilus-Seneca/discussions) · [Contact](mailto:contact@nautilus.finance)

## Build with Seneca

Connect reasoning models, coding agents, quantitative systems, and financial applications to structured probabilistic market intelligence through APIs and the hosted Model Context Protocol (MCP).

| Integration | Quickstart | Research |
| :--- | :--- | :--- |
| OpenAI Responses API | [Connect a reasoning agent](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/openai-responses-api.md) | [Read article](https://www.tomserres.com/p/autonomous-quant-agents-grounding) |
| OpenAI Codex CLI | [Connect Codex](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/codex-cli.md) | [Read article](https://www.tomserres.com/p/autonomous-quant-agents-grounding) |
| Anthropic Claude Code | [Connect Claude Code](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/claude-code.md) | [Read article](https://www.tomserres.com/p/plugging-seneca-into-claude-code) |
| ChatGPT / Claude.ai | [Connect using OAuth](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/oauth-connectors.md) | Custom connectors |
| Custom MCP clients | [Connect your application](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/custom-clients.md) | [MCP specification](https://modelcontextprotocol.io/) |

### Hosted MCP gateway

```text
https://api.nautilus.finance/mcp
```

Remote Streamable HTTP over HTTPS. Connect using Seneca API credentials or OAuth for supported custom connectors. [Authentication](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/authentication.md) · [Request credentials](https://nautilus.finance/apply).

![Seneca hosted MCP architecture](../assets/mcp-architecture-v2.svg)

### Six MCP tools

| Tool | Intelligence | Forecast credits |
| :--- | :--- | ---: |
| `list_assets` | Supported assets, horizons, units and glossary | 0 |
| `latest_forecast` | Latest summary or full forecast distribution | 1 |
| `forecast_at` | Forecast issued on a specific bar | 1 |
| `forecast_history` | Historical forecasts, up to 168 rows per request | 1 per row |
| `realized_scores` | Recent calibration and statistical verification | 0 |
| `market_data` | Actual hourly or 15-minute market bars | 0 |

Bitcoin, Ethereum and Solana forecasts are published hourly, with horizons of 1–4 hours. [Full tool reference](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/forecast-tools.md).

## Developer resources

| Repository | Description |
| :--- | :--- |
| [seneca-mcp](https://github.com/Nautilus-Seneca/seneca-mcp) | Hosted MCP integration guides, client configurations, six tools and 12 agent workflows. |
| [forecast-examples](https://github.com/Nautilus-Seneca/forecast-examples) | Eight executable Python research examples, REST API utilities and empirical forecast verification. |

**Consume. Interpret. Verify. Build.** Connect agents through MCP, analyze probabilistic forecasts, and evaluate them against realized market data using the companion Python examples.

[Getting started](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/getting-started.md) · [Agent workflows](https://github.com/Nautilus-Seneca/seneca-mcp/tree/main/workflows) · [Forecast verification](https://github.com/Nautilus-Seneca/seneca-mcp/blob/main/docs/forecast-verification.md) · [Python examples](https://github.com/Nautilus-Seneca/forecast-examples/tree/main/examples)

### Agent skills & context

[Seneca agent instructions](https://github.com/Nautilus-Seneca/forecast-examples/blob/main/AGENTS.md) · [Seneca Forecasts skill](https://github.com/Nautilus-Seneca/forecast-examples/blob/main/skills/seneca-forecasts/SKILL.md) · [Python REST client](https://github.com/Nautilus-Seneca/forecast-examples/blob/main/seneca.py)

## Developer community

Join developers, quantitative researchers and financial professionals exploring and building with Seneca. Our [GitHub Discussions](https://github.com/orgs/Nautilus-Seneca/discussions) bring together integration support, forecast intelligence, Market Physics research, project showcases and product feedback.

| Community resource | Explore |
| :--- | :--- |
| Start here | [Developer ecosystem introduction](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/1) · [Introduce yourself](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/9) |
| Technical support | [Developer support & troubleshooting](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/11) · [Claude Code](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/2) · [OpenAI & Codex](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/3) |
| Forecast intelligence | [The forecast is a distribution](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/4) · [Forecast calibration](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/5) · [Eight research examples](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/6) |
| Build & contribute feedback | [Built with Seneca](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/7) · [Feature requests](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/10) · [Asset-class poll](https://github.com/Nautilus-Seneca/seneca-mcp/discussions/8) |

[Join the developer community](https://github.com/orgs/Nautilus-Seneca/discussions)

## The Seneca platform

![Shared architecture and specialized asset-class models](../assets/frontier-models.svg)

Seneca combines financial market-state encoding, transformer-based temporal representations, generative diffusion, automated model training and selection, and statistical validation within a unified research and production architecture.

Digital assets (BTC, ETH, SOL) are in production. The architecture is designed to extend to equities (including ES, NQ, RTY, YM futures), commodities, rates, FX, and other financial markets, subject to data availability and market-specific validation.

**Asset-class agnostic architecture. Market-specific models.**

## Forecast intelligence

![Illustrative forecast distribution and intelligence components](../assets/forecast-intelligence.svg)

Seneca produces structured forecast objects rather than single-point predictions. These objects describe direction, magnitude, potential trajectories, quantiles, and uncertainty. Resolved forecasts support statistical verification and calibration research.

## Composable financial intelligence

| Consume | Embed | Distribute |
| :--- | :--- | :--- |
| Incorporate forecasts into proprietary models and applications. | Integrate intelligence into trading, risk, analytics, and agentic workflows. | Explore licensed distribution through existing financial platforms and customer ecosystems. |

Applications include quantitative research, systematic trading, execution, portfolio construction, hedging, market making, financial analytics, prediction-market research, and autonomous agents. Downstream systems retain responsibility for their own risk and execution controls.

## Research & publications

Our research explores Market Physics: the study of financial market state, probability, uncertainty, trajectory, and transition.

**[Autonomous Quant Agents: Powering OpenAI Responses API and Codex CLI with Seneca](https://www.tomserres.com/p/autonomous-quant-agents-grounding)**  
November 19, 2026 · Reasoning agents, probabilistic modeling, and downstream mathematical risk controls.

**[Plugging Seneca into Claude Code: Native Probabilistic Intelligence in Your Terminal](https://www.tomserres.com/p/plugging-seneca-into-claude-code)**  
November 18, 2026 · Hosted MCP and terminal-native quantitative engineering.

## Get early access

We welcome developers, researchers, financial institutions, and teams building with probabilistic intelligence.

[Request Early Access](https://nautilus.finance/apply) · [Enterprise & research inquiries](mailto:contact@nautilus.finance)

Our public resources support an accessible developer ecosystem. Seneca's underlying models, weights, training infrastructure, and proprietary research remain the intellectual property of Nautilus Labs. Public resource licensing is governed by the applicable repository terms.

---

[Website](https://www.nautilus.finance/) · [LinkedIn](https://www.linkedin.com/company/nautilus-finance) · [X](https://x.com/nautilusfinance) · [Contact](mailto:contact@nautilus.finance)

Copyright © 2026 Nautilus Labs Inc.
