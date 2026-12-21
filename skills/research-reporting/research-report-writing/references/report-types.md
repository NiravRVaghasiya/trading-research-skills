# Report types and their sections

| Field | Value |
|---|---|
| Scope | The twelve report types, which skills feed each, and the sections each must contain |
| Used by | `research-report-writing` (steps 1 and 4) |
| Version | 0.1.0 |
| Last reviewed | 2026-12-21 |

Every report also carries the ten required elements listed in the skill
(date and scope, sources and provenance, data period and freshness,
methodology, assumptions, results, limitations, risks, missing information,
citations). The sections below are the **results** part for each type. The
full templates in `templates/` (when the repository is available) contain
both.

## Choosing the type

| Report type | Template file | Main source skills |
|---|---|---|
| Market analysis | `market-analysis.md` | market-regime-analysis, cross-asset-analysis, trend-analysis, volatility-analysis |
| Technical analysis | `technical-analysis.md` | technical-analysis skills, data-quality-audit |
| Strategy research | `strategy-research.md` | strategy-hypothesis, strategy-rule-specification, strategy-robustness-assessment, strategy-documentation |
| Backtest results | `backtest-report.md` | backtest-reporting, backtest-design, transaction-cost-modelling |
| Statistical validation | `statistical-validation.md` | statistical-validation skills |
| Company research | `company-research.md` | fundamental-analysis skills |
| Macro outlook | `macro-outlook.md` | macro-indicator-analysis, business-cycle-analysis, central-bank-policy, event-impact-scenarios |
| Portfolio analysis | `portfolio-report.md` | portfolio-management skills |
| Risk assessment | `risk-report.md` | risk-management skills, var-cvar-estimation, portfolio-stress-testing |
| Investment thesis | `investment-thesis.md` | investment-thesis |
| Trade journal | `trade-journal.md` | paper-trading skills |
| Research audit | `research-audit.md` | research-audit, backtest-audit |

If two types fit, choose the one whose reader decision is closer to the
user's purpose, and mention the other.

## Results sections by type

**Market analysis:** market and period; regime and its evidence; trend,
volatility and breadth; cross-asset signals; scheduled events; alternative
readings; what would change the view.

**Technical analysis:** instrument, frequency and adjustment; trend; momentum;
volatility; volume; support and resistance with method; multi-timeframe
agreement; invalidation levels. No price forecasts; conditions only.

**Strategy research:** hypothesis and mechanism; rules and version;
evidence log; robustness matrix; disposition with trial count; weaknesses;
next tests.

**Backtest results:** headline labelled "historical simulation";
strategy and version; assumptions (timing, fills, costs, sizing); results
table, gross and net, with benchmark; trade statistics; drawdowns;
uncertainty and sensitivity; bias status table; reproduction details.

**Statistical validation:** claim tested; tests completed, with method,
result and interpretation; tests not done; trial count and adjusted
result; disposition.

**Company research:** business; statements; growth; profitability and
balance sheet; earnings quality; competition, management, capital
allocation; valuation with sensitivity; findings apart from
interpretation.

**Macro outlook:** current state by indicator, with release dates and
vintages; cycle phase and confidence; policy path and market pricing;
scenarios with triggers; watch list of releases. Probabilities only if
sourced.

**Portfolio analysis:** holdings and weights at the valuation date;
exposures; risk contributions against budget; attribution against the
benchmark; drawdowns; rebalancing needs.

**Risk assessment:** limit dashboard; exposures and concentration; VaR or
expected shortfall with method; stress and reverse stress; liquidity;
leverage and counterparties; breaches and policy responses; *Not checked*
items.

**Investment thesis:** what the price implies; points of difference;
scenarios; catalysts; disconfirming evidence; monitoring list.

**Trade journal:** header with conventions; PAPER and LIVE summary tables
kept apart; trade records with dated entries; reviews.

**Research audit:** item audited and version; independence level; claims
checked; findings by severity; verdict; what would change it.
