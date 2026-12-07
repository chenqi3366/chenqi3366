# Hi, I'm chenqi3366

Independent developer focused on **quantitative systems reliability, zero-dependency Python tooling, and automated market data & execution infrastructure**.

### Engineering Principles
- **Determinism & Auditability**: Strict separation between signal generation, execution bridges, and read-only monitoring.
- **Zero-Dependency First**: Prefer pure Python stdlib for critical peripheral tooling (dashboards, alert gateways, integrity guards).
- **Fail-Safe & Privacy-by-Default**: Hard pre-flight sanitization before outbound notifications, atomic file persistence, and automated regression test gates on every change.

### Featured Open-Source Projects

[![zero-dep-svg-dashboard CI](https://github.com/chenqi3366/zero-dep-svg-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/zero-dep-svg-dashboard/actions/workflows/ci.yml)
[![tg-privacy-guard CI](https://github.com/chenqi3366/tg-privacy-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/chenqi3366/tg-privacy-guard/actions/workflows/ci.yml)

▶ **[Live Demo — zero-dep-svg-dashboard](https://chenqi3366.github.io/zero-dep-svg-dashboard/)** — single-file offline HTML + inline SVG dashboard, zero CDN, zero network requests.

| Repository | Description | Stack |
| --- | --- | --- |
| [**zero-dep-svg-dashboard**](https://github.com/chenqi3366/zero-dep-svg-dashboard) | Pure Python stdlib generator for zero-CDN, single-file offline HTML + inline SVG financial & telemetry dashboards (dual-layer NAV/drawdown, semicircle drift gauge, atomic write). | Python 3.10+ (stdlib only), Inline SVG, pytest |
| [**tg-privacy-guard**](https://github.com/chenqi3366/tg-privacy-guard) | Privacy-first Telegram notifier and 3-stage dead-man's switch with pre-flight regex red-line guards that block sensitive account/balance/token leaks before HTTP dispatch. | Python 3.10+ (stdlib only), pytest |

### Core Stack
`Python` · `GitHub Actions CI` · `Quantitative Backtesting & Telemetry` · `Resilient Multi-Source Ingestion` · `Offline SVG Visualization`
