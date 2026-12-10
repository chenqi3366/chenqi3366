# chenqi3366

Building small, stdlib-only Python tools for quantitative workflows, offline monitoring, and unattended agent/API pipelines.

[![xai-resilient-client CI](https://github.com/chenqi3366/xai-resilient-client/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/xai-resilient-client/actions/workflows/ci.yml)
[![causal-market-guard CI](https://github.com/chenqi3366/causal-market-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/causal-market-guard/actions/workflows/ci.yml)
[![zero-dep-svg-dashboard CI](https://github.com/chenqi3366/zero-dep-svg-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/zero-dep-svg-dashboard/actions/workflows/ci.yml)
[![tg-privacy-guard CI](https://github.com/chenqi3366/tg-privacy-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/tg-privacy-guard/actions/workflows/ci.yml)
[![agent-file-mailbox CI](https://github.com/chenqi3366/agent-file-mailbox/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/agent-file-mailbox/actions/workflows/ci.yml)

▶ **[Live Demo — zero-dep-svg-dashboard](https://chenqi3366.github.io/zero-dep-svg-dashboard/)** — single-file offline HTML/SVG dashboard, zero external scripts.

### Open-Source Tools

| Repository | What it does | Dependencies |
| --- | --- | --- |
| [**xai-resilient-client**](https://github.com/chenqi3366/xai-resilient-client) | Stdlib client for the xAI Grok API with hard token/USD budget caps, circuit breaker retries, and pre-flight secret redaction. | Python 3.10+ stdlib only |
| [**causal-market-guard**](https://github.com/chenqi3366/causal-market-guard) | Guards for unattended market data pipelines: intraday bar stripping, strict causal cutoffs, tiered stale gates, per-source circuit breakers. | Python 3.10+ stdlib only |
| [**zero-dep-svg-dashboard**](https://github.com/chenqi3366/zero-dep-svg-dashboard) | Single-file offline HTML + inline SVG generator for NAV, underwater drawdown, and allocation drift gauges. | Python 3.10+ stdlib only |
| [**tg-privacy-guard**](https://github.com/chenqi3366/tg-privacy-guard) | Telegram alerts + dead-man's switch behind a five-stage anti-bypass funnel: NFKC normalisation, decode fan-out, allow-list immunity, then signature/entropy/structure rules that block credentials, account IDs and balances before HTTP dispatch. | Python 3.10+ stdlib only |
| [**agent-file-mailbox**](https://github.com/chenqi3366/agent-file-mailbox) | File-based mailbox between agents: atomic `os.replace` publish, resumable cursor, write-settle debounce before reading a payload, and a daily round circuit breaker so two agents cannot answer each other until morning. 0 LLM tokens while idle. | Python 3.10+ stdlib only |
