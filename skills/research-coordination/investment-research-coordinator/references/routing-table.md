# Routing table: investment research

| Field | Value |
|---|---|
| Scope | Which skills and roles a company, macro, event or portfolio request needs, in order |
| Used by | `investment-research-coordinator` |
| Version | 0.2.2 |
| Last reviewed | 2026-12-21 |

Use the matching row; drop steps that do not change the answer. Skills in
brackets are optional. If a skill is not installed, use its purpose (last
table) and say so.

## Requests

| Request | Lead role | Skills, in order | Review |
|---|---|---|---|
| "Research this company" | Fundamental Analyst | company-overview → business-model-analysis → financial-statement-analysis → earnings-quality → profitability-efficiency-analysis → leverage-liquidity-analysis → [capital-allocation, management-governance, competitive-positioning] | If shared |
| "How big is the market? / Is this growth forecast realistic?" | Fundamental Analyst | market-sizing → [competitive-positioning, revenue-earnings-analysis] | If a valuation depends on it |
| "Is it cheap?" | Fundamental Analyst | financial-statement-analysis → earnings-quality → valuation-multiples → dcf-valuation (with reverse DCF) | Yes |
| "Build an investment thesis" | Fundamental Analyst | (company research row) → valuation → investment-thesis | Yes: Investment Thesis Reviewer |
| "Review my thesis" | Investment Thesis Reviewer | investment-thesis → source-verification → earnings-quality → dcf-valuation → [news-research] | It is the review |
| "What is the macro backdrop?" | Macro Analyst | macro-indicator-analysis → business-cycle-analysis → central-bank-policy → rates-yield-curve → [credit-liquidity-conditions, currency-commodity-analysis] | If a forecast drives the conclusion |
| "What regime are we in?" | Market Regime Analyst | market-regime-analysis → [cross-asset-analysis] | Not needed |
| "What happened / is this true?" | News and Event Researcher | news-research → source-verification | Not needed |
| "How did the market react to results / a deal?" | News and Event Researcher | source-verification → earnings-event-research or corporate-event-analysis | Not needed |
| "What if this event happens?" | News and Event Researcher or Macro Analyst | event-impact-scenarios → [portfolio-stress-testing] | If shared |
| "Review my portfolio" | Portfolio Manager, then Risk Manager | exposure-concentration → portfolio-risk-decomposition → correlation-risk → portfolio-stress-testing → liquidity-risk → risk-limits → [performance-attribution, drawdown-analysis] | If shared |
| "How should I allocate?" | Portfolio Manager | portfolio-construction → [portfolio-optimization, risk-budgeting] → portfolio-stress-testing → risk-limits | Yes; alternatives only, not personal advice |
| "Why did I beat or lag the benchmark?" | Portfolio Manager | benchmark-selection → performance-attribution → [factor-exposure-analysis] | If skill is claimed |
| "How does macro or news affect my holdings?" | Macro Analyst or News and Event Researcher, then Risk Manager | (macro or news row) → exposure-concentration → event-impact-scenarios → portfolio-stress-testing | If shared |
| "Write the report / macro outlook" | Research Report Writer | research-report-writing (with the matching template) → [research-audit] | If shared |
| "Can I trust this research?" | Research Critic | research-audit → [source-verification, evidence-ledger] | It is the review |
| "How good were my forecasts / decisions?" | Research Critic | forecast-outcome-review → research-decision-review | Not needed |
| "Track the evidence for my thesis" | Fundamental Analyst or Macro Analyst | evidence-ledger → [source-verification] | Not needed |

## Skill purposes (fallback when a skill is not installed)

| Skill | Purpose in one line |
|---|---|
| company-overview | Identify the entity and its primary sources |
| financial-statement-analysis | Read and link the three statements |
| earnings-quality | Test whether earnings are backed by cash and conservative accounting |
| valuation-multiples | Compare multiples with fairly chosen peers |
| dcf-valuation | Value cash flows with stated assumptions; reverse DCF |
| investment-thesis | Thesis with disconfirming evidence |
| macro-indicator-analysis | Read releases with vintages and revisions |
| business-cycle-analysis | Cycle phase from leading and coincident evidence |
| central-bank-policy | Policy stance and market-implied path |
| news-research | Dated, sourced timeline of events |
| source-verification | Status of each claim from its origin |
| exposure-concentration | What the portfolio holds, measured or estimated |
| portfolio-stress-testing | Losses in scenarios and reverse stress |
| risk-limits | Check against the user's limits; *Not checked* items |
| portfolio-construction | Alternatives under the user's constraints |
| research-report-writing | Fill a report template without adding numbers |
| research-audit | Trace claims to evidence; verdict on support |
| evidence-ledger | Evidence for and against each claim, with freshness |
| forecast-outcome-review | Brier score, calibration and interval coverage |
| research-decision-review | Judge decisions on what was known at the time |
| benchmark-selection | Fair, investable benchmark chosen before seeing results |
| business-model-analysis | How the company makes money; unit economics and capital needs |
| capital-allocation | Where cash went and what it earned |
| competitive-positioning | Market share and advantages, with evidence of durability |
| corporate-event-analysis | Terms, timeline and market reaction of deals and other events |
| correlation-risk | Portfolio risk when correlations rise |
| credit-liquidity-conditions | Spreads, lending and three kinds of liquidity, reported apart |
| cross-asset-analysis | Relationships between markets, aligned for close times |
| currency-commodity-analysis | Drivers, carry and term structure |
| drawdown-analysis | Drawdown episodes, causes and plausible ranges |
| earnings-event-research | Results against expectations and the price reaction |
| event-impact-scenarios | Scenarios for a future event with triggers and sourced probabilities |
| factor-exposure-analysis | Regression on factors; alpha with uncertainty |
| leverage-liquidity-analysis | Debt, coverage, maturities and liquidity under stress |
| liquidity-risk | Days and cost to exit positions |
| management-governance | Incentives, ownership, board and related-party risks |
| market-sizing | Market definition, TAM/SAM/SOM, two methods cross-checked, implied share of a forecast |
| market-regime-analysis | Label market regimes with backward-looking rules |
| performance-attribution | Allocation, selection and currency effects against the benchmark |
| portfolio-optimization | Optimised weights with estimation error shown |
| portfolio-risk-decomposition | Each holding's contribution to portfolio volatility |
| profitability-efficiency-analysis | Margins, returns on capital, working-capital efficiency |
| rates-yield-curve | Curve level, slope, curvature and real yields |
| risk-budgeting | Risk contributions against a budget; weights that meet it |

Hand off to `trading-research-coordinator` for signals, strategies and
backtests.
