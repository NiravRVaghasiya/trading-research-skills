# Routing table: trading research

| Field | Value |
|---|---|
| Scope | Which skills and roles a trading research request needs, in order |
| Used by | `trading-research-coordinator` |
| Version | 0.2.1 |
| Last reviewed | 2026-12-21 |

Use the row that matches the request; drop steps that do not change the
answer. Skills in brackets are optional for that row. If a skill is not
installed, use its purpose (last table) and say so.

## Requests

| Request | Lead role | Skills, in order | Review |
|---|---|---|---|
| "Is my data OK?" | Data Quality Analyst | market-data-inspection → data-provenance-freshness → data-quality-audit → [timestamp-integrity, missing-data-analysis, corporate-action-adjustments] | Not needed |
| "What is this chart showing?" | Technical Analyst | data-quality-audit → trend-analysis → volatility-analysis → [momentum-analysis, volume-analysis, support-resistance-research, multi-timeframe-analysis] | Not needed |
| "How risky / how good were these returns?" | Quantitative Researcher | data-quality-audit → return-calculation → volatility-estimation → risk-adjusted-performance → [var-cvar-estimation, return-distribution-analysis, bootstrap-confidence-intervals] | If shared |
| "Does this signal predict anything?" | Quantitative Researcher | data-quality-audit → signal-evaluation → multiple-testing-adjustment → [permutation-testing] | Yes if positive |
| "Research this strategy idea" | Strategy Researcher | strategy-hypothesis → strategy-rule-specification → benchmark-selection → backtest-design → (data checks) → vectorized-backtest or event-driven-backtest → transaction-cost-modelling → backtest-reporting → parameter-sensitivity → out-of-sample-validation → strategy-robustness-assessment | Yes |
| "Is this backtest any good?" | Backtest Auditor | backtest-audit → backtest-accounting-review → [multiple-testing-adjustment, backtest-overfitting-probability, monte-carlo-robustness] | It is the review |
| "When does it work?" | Market Regime Analyst | market-regime-analysis → strategy-regime-analysis | If a filter is proposed |
| "How big should this trade be?" | Risk Manager | position-sizing → gap-risk → [liquidity-risk] | Not needed |
| "Which of these strategies is better?" | Strategy Researcher | benchmark-selection → strategy-comparison → multiple-testing-adjustment | Yes |
| "Paper trade this setup" | Strategy Researcher, then Risk Manager | paper-trade-planning → position-sizing → risk-reward-scenarios → trade-journaling → paper-position-monitoring (each update) | Not needed |
| "Review my paper trades" | Strategy Researcher | trade-review (each closed trade) → paper-trading-performance → [strategy-documentation] | If a rule change is proposed |
| "Write this up" | Research Report Writer | research-report-writing (with the matching template) → [research-audit] | If shared |
| "What have I tried? / log this" | Strategy Researcher | research-journal → hypothesis-tracking → [research-decision-review] | Not needed |

## Skill purposes (fallback when a skill is not installed)

| Skill | Purpose in one line |
|---|---|
| data-quality-audit | Find invalid, missing, duplicate or implausible values without changing data |
| data-provenance-freshness | Record source, age and vintage of data |
| trend-analysis | Direction and strength of trend with stated indicators |
| volatility-analysis | How much the instrument moves; ATR and bands |
| return-calculation | Correct simple, log, cumulative and annualised returns |
| risk-adjusted-performance | Sharpe, Sortino, drawdown, information ratio with uncertainty |
| signal-evaluation | Whether a signal relates to later returns, honestly tested |
| strategy-hypothesis | Mechanism and how it could be proven wrong |
| strategy-rule-specification | Rules exact enough to code identically |
| backtest-design | Test plan with bias controls and reserved data |
| transaction-cost-modelling | Fees, spread and slippage in results |
| out-of-sample-validation | One planned test on reserved data |
| strategy-robustness-assessment | Evidence-based disposition |
| backtest-audit | Eleven-area audit of a backtest |
| multiple-testing-adjustment | Correcting results for the number of trials |
| position-sizing | Size from risk rules; loss at stop and in a gap |
| paper-trade-planning | Hypothetical entry, exit, size and order ticket written before entry |
| risk-reward-scenarios | Outcomes in money and R; break-even win rate; gap past the stop |
| paper-position-monitoring | Apply the frozen plan to user-supplied prices |
| trade-journaling | Append-only journal; PAPER and LIVE kept apart |
| trade-review | Rule compliance; process versus outcome; lessons |
| paper-trading-performance | Expectancy, attribution and small-sample limits for paper trades |
| research-report-writing | Fill a report template without adding numbers |
| research-journal | Dated research log, rejected ideas and trial counts |
| hypothesis-tracking | Register with criteria fixed before testing |
| backtest-accounting-review | Check that trades, cash, costs and equity reconcile |
| backtest-overfitting-probability | Chance that the best in-sample variant lags out of sample |
| backtest-reporting | Honest backtest report with defined metrics and bias status |
| benchmark-selection | Fair, investable benchmark chosen before seeing results |
| bootstrap-confidence-intervals | Intervals by resampling, with blocks for dependence |
| corporate-action-adjustments | Adjust prices for splits and dividends; log the factors |
| event-driven-backtest | Bar-by-bar simulation with orders, fills and a ledger |
| gap-risk | Loss when price opens past a stop |
| liquidity-risk | Days and cost to exit positions |
| market-data-inspection | Profile a supplied file: columns, types, dates, units |
| market-regime-analysis | Label market regimes with backward-looking rules |
| missing-data-analysis | Find and treat gaps without hiding them |
| momentum-analysis | RSI, MACD and rate of change read against their own history |
| monte-carlo-robustness | Outcome and drawdown ranges from reordered or resampled trades |
| multi-timeframe-analysis | Agreement of readings across timeframes, completed bars only |
| parameter-sensitivity | Whether a chosen setting survives nearby values |
| permutation-testing | Whether a result beats shuffled versions of the signal |
| research-audit | Trace claims to evidence; verdict on support |
| research-decision-review | Judge decisions on what was known at the time |
| return-distribution-analysis | Shape, tails and dependence of returns |
| strategy-comparison | Compare strategies over the same period with uncertainty |
| strategy-documentation | Strategy record: versions, evidence log, status |
| strategy-regime-analysis | Strategy results by regime, with episode counts |
| support-resistance-research | Zones of past reactions with touch counts |
| timestamp-integrity | Time zones, ordering, duplicates and bar-label conventions |
| var-cvar-estimation | Loss thresholds and tail averages with stated method |
| vectorized-backtest | Whole-column backtest with positions lagged against signals |
| volatility-estimation | Choose and qualify a volatility estimator |
| volume-analysis | Relative volume, OBV, VWAP and price-volume confirmation |

Hand off to `investment-research-coordinator` for company, macro, news,
portfolio or risk-limit work.
