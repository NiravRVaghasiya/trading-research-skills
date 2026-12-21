# Roadmap and coverage

Milestones follow the fifteen build prompts used to create the bundle.
"Build prompt N" and "Prompt N" below refer to that plan. The prompt file
(`trading-research-skills-build-prompts.md`) was removed in release 0.15.0
and stays in the Git history (commit e685b5b).

## Milestones

| # | Milestone | Main output | Status |
|---|---|---|---|
| 1 | Identity, scope and content architecture | README, rules, compatibility notes, this roadmap | Done (v0.1.0) |
| 2 | Authoring standard and templates | Skill, strategy, role, reference and example templates; review checklist; one complete example skill | Done (v0.2.0) |
| 3 | Market data and data quality | `skills/market-data/` (9 skills), `examples/market-data/` | Done (v0.3.0) |
| 4 | Technical and quantitative analysis | `skills/technical-analysis/` (9 skills), `skills/quantitative-analysis/` (7 skills), 3 examples | Done (v0.4.0) |
| 5 | Strategy research and definitions | `strategies/` (20 definitions, 10 families), `skills/strategy-research/` (11 skills), 1 example | Done (v0.5.0) |
| 6 | Backtesting | `skills/backtesting/` (9 skills), `skills/statistical-validation/` (first 3 skills), 1 example | Done (v0.6.0) |
| 7 | Statistical validation and audit | `skills/statistical-validation/` (7 more skills, 10 in all), `examples/statistical-validation/` (1 example) | Done (v0.7.0) |
| 8 | Fundamental and valuation research | `skills/fundamental-analysis/` (13 skills), templates `company-research` and `investment-thesis`, `examples/company-research/` (1 example) | Done (v0.8.0) |
| 9 | Macro, cross-asset, news and events | `skills/macro-analysis/` (8 skills), `skills/news-and-sentiment/` (6 skills), 2 examples | Done (v0.9.0) |
| 10 | Portfolio and risk management | `skills/portfolio-management/` (7 skills), `skills/risk-management/` (10 skills), 1 example | Done (v0.10.0) |
| 11 | Specialist roles and coordination | `agents/` (14 roles), `skills/research-coordination/` (2 coordinator skills), 1 example | Done (v0.11.0) |
| 12 | Paper trading, reporting, knowledge management | `skills/paper-trading/` (6 skills), `skills/research-reporting/` (2 skills), `skills/knowledge-management/` (5 skills), `templates/` (10 more, 12 in all), `examples/paper-trading/` (1 example) | Done (v0.12.0) |
| 13 | Catalogue completion and review | Coverage matrix with completion status; catalogue review of all 114 skills; 15 skills revised, 14 cross-links added, 1 contradiction resolved | Done (v0.13.0) |
| 14 | Portability review | COMPATIBILITY.md rewritten with documented support per platform (re-read 2026-12-21); capability fallbacks in all 114 skills; coordinator fallback tables completed | Done (v0.14.0) |
| 15 | Final content, research and safety audit | Verdict *Ready with documented limitations*; 8 minor defects fixed (10 files); prioritised defect and limitation list; README, COMPATIBILITY, CONTRIBUTING and CHANGELOG updated | Done (v0.15.0) |

Category folders are created when their first real file is written, so the
repository never holds empty placeholders.

## Coverage matrix: 60 core skill areas

Reviewed in milestone 13 (2026-12-21). Status values:

- **Complete:** a real `SKILL.md` that meets every completion rule of build
  prompt 13 on a self-review: a specific use case; a numbered workflow with
  a stop-and-ask condition; required and optional inputs, each saying what
  happens when it is missing; data labels and data-quality requirements;
  limitations and risk controls; references that resolve; near-neighbour
  skills pointing to each other; no known contradiction with another skill.
  It does **not** mean independently reviewed: no skill reaches version
  1.0.0 before milestone 15.
- **Partial:** covers only part of the area. **Missing:** no skill.
- **Needs revision:** fails a completion rule.
- **Drafted:** written and self-reviewed but not yet checked against the
  completion rules (now used only for non-skill content).

"Refs" counts reference files inside the area's skill folders. "Example"
says whether a worked example in `examples/` uses the area's skill or
strategy family. "Portability" is the milestone-14 content review: *Pass*
means the area's skill works when copied alone and states what to do with no
file access, no code execution and no browsing. It is not a platform test;
see [COMPATIBILITY.md](COMPATIBILITY.md).

| # | Area | Skill(s) | Milestone | Status | Refs | Example | Portability |
|---|---|---|---|---|---|---|---|
| **A** | **Market data and data quality** | | | | | | | |
| 1 | Market data ingestion and inspection | `market-data-inspection` | 3 | Complete | 2 | No | Pass |
| 2 | Data normalization | `data-normalization` | 3 | Complete | 1 | No | Pass |
| 3 | Data quality auditing | `data-quality-audit`, `timestamp-integrity` | 2-3 | Complete | 2 | Yes | Pass |
| 4 | Missing-data analysis | `missing-data-analysis` | 3 | Complete | 1 | No | Pass |
| 5 | Corporate-action awareness | `corporate-action-adjustments` | 3 | Complete | 1 | Yes | Pass |
| 6 | Multi-timeframe data analysis | `multi-timeframe-data` | 3 | Complete | 1 | Yes | Pass |
| 7 | Market calendar awareness | `market-calendar-sessions` | 3 | Complete | 1 | No | Pass |
| 8 | Data provenance and freshness | `data-provenance-freshness` | 3 | Complete | 0 | No | Pass |
| **B** | **Technical and quantitative analysis** | | | | | | | |
| 9 | Technical indicator analysis | `technical-indicator-analysis` | 4 | Complete | 1 | Yes | Pass |
| 10 | Price action analysis | `price-action-analysis` | 4 | Complete | 0 | No | Pass |
| 11 | Trend analysis | `trend-analysis` | 4 | Complete | 2 | Yes | Pass |
| 12 | Momentum analysis | `momentum-analysis` | 4 | Complete | 4 | Yes | Pass |
| 13 | Volatility analysis | `volatility-analysis` | 4 | Complete | 3 | Yes | Pass |
| 14 | Volume analysis | `volume-analysis` | 4 | Complete | 3 | No | Pass |
| 15 | Support and resistance research | `support-resistance-research` | 4 | Complete | 1 | No | Pass |
| 16 | Market structure analysis | `market-structure-analysis` | 4 | Complete | 1 | No | Pass |
| 17 | Statistical market analysis | `return-distribution-analysis`, supported by the other six quantitative skills (below) | 4 | Complete | 1 | Yes | Pass |
| **C** | **Strategy research and signals** | | | | | | | |
| 18 | Strategy hypothesis development | `strategy-hypothesis` | 5 | Complete | 0 | Yes | Pass |
| 19 | Trend-following research | `strategy-family-research` + `strategies/trend-following/` | 5 | Complete | 1 | Yes | Pass |
| 20 | Momentum strategy research | `strategy-family-research` + `strategies/momentum/` | 5 | Complete | 1 | No | Pass |
| 21 | Breakout strategy research | `strategy-family-research` + `strategies/breakout/` | 5 | Complete | 1 | Yes | Pass |
| 22 | Mean-reversion research | `strategy-family-research` + `strategies/mean-reversion/` | 5 | Complete | 1 | No | Pass |
| 23 | Relative-strength research | `strategy-family-research` + `strategies/relative-strength/` | 5 | Complete | 1 | No | Pass |
| 24 | Volume-flow strategy research | `strategy-family-research` + `strategies/volume-flow/` | 5 | Complete | 1 | No | Pass |
| 25 | Multi-factor strategy research | `strategy-family-research` + `strategies/factor-investing/` | 5 | Complete | 1 | No | Pass |
| 26 | Trading signal evaluation | `signal-evaluation` | 5 | Complete | 1 | Yes | Pass |
| **D** | **Backtesting and validation** | | | | | | | |
| 27 | Backtest design | `backtest-design` | 6 | Complete | 1 | Yes | Pass |
| 28 | Vectorized backtest methodology | `vectorized-backtest` | 6 | Complete | 1 | No | Pass |
| 29 | Event-driven backtest methodology | `event-driven-backtest` | 6 | Complete | 0 | Yes | Pass |
| 30 | Transaction-cost modelling | `transaction-cost-modelling` | 6 | Complete | 0 | No | Pass |
| 31 | Walk-forward testing | `walk-forward-validation` (rolling and expanding windows) | 6 | Complete | 0 | Yes | Pass |
| 32 | Out-of-sample validation | `out-of-sample-validation` | 6 | Complete | 0 | No | Pass |
| 33 | Parameter sensitivity analysis | `parameter-sensitivity` (formal test of a chosen setting; `parameter-research` already covers planning and reading a grid) | 6 | Complete | 1 | Yes | Pass |
| 34 | Monte Carlo robustness analysis | `monte-carlo-robustness` (trade order, resampling, skipped trades) | 7 | Complete | 0 | Yes | Pass |
| 35 | Backtest auditing | `backtest-audit` (eleven areas; uses the dispositions of `strategy-robustness-assessment`) | 7 | Complete | 1 | Yes | Pass |
| **E** | **Fundamental and company research** | | | | | | | |
| 36 | Company research | `company-overview` | 8 | Complete | 1 | No | Pass |
| 37 | Financial statement analysis | `financial-statement-analysis` (all three statements), supported by `profitability-efficiency-analysis` and `leverage-liquidity-analysis` | 8 | Complete | 3 | Yes | Pass |
| 38 | Valuation analysis | `valuation-multiples` (includes comparable companies), `dcf-valuation` | 8 | Complete | 2 | Yes | Pass |
| 39 | Earnings analysis | `revenue-earnings-analysis`, `earnings-quality` | 8 | Complete | 1 | Yes | Pass |
| 40 | Business quality assessment | `business-model-analysis`, with returns from `profitability-efficiency-analysis` and durability from `competitive-positioning` | 8 | Complete | 1 | Yes | Pass |
| 41 | Competitive positioning | `competitive-positioning` | 8 | Complete | 0 | No | Pass |
| 42 | Investment thesis development | `investment-thesis` | 8 | Complete | 0 | Yes | Pass |
| **F** | **Macro and cross-asset research** | | | | | | | |
| 43 | Macroeconomic analysis | `macro-indicator-analysis` (inflation, labour market and growth, with release-vintage rules), `business-cycle-analysis`, `credit-liquidity-conditions` | 9 | Complete | 5 | Yes | Pass |
| 44 | Central-bank policy analysis | `central-bank-policy` | 9 | Complete | 1 | No | Pass |
| 45 | Interest-rate and yield-curve analysis | `rates-yield-curve` | 9 | Complete | 1 | No | Pass |
| 46 | Currency and commodity analysis | `currency-commodity-analysis` | 9 | Complete | 2 | No | Pass |
| 47 | Cross-asset analysis | `cross-asset-analysis` | 9 | Complete | 0 | No | Pass |
| 48 | Market regime analysis | `market-regime-analysis` (the market itself; `strategy-regime-analysis` covers strategy results by regime) | 9 | Complete | 1 | Yes | Pass |
| **G** | **News, events and sentiment** | | | | | | | |
| 49 | News research | `news-research`, with `source-verification` for checking claims | 9 | Complete | 1 | Yes | Pass |
| 50 | Sentiment analysis | `sentiment-analysis` | 9 | Complete | 1 | No | Pass |
| 51 | Earnings-event research | `earnings-event-research` | 9 | Complete | 1 | No | Pass |
| 52 | Corporate-event analysis | `corporate-event-analysis`, with `event-impact-scenarios` for events still to come | 9 | Complete | 0 | Yes | Pass |
| **H** | **Portfolio and risk** | | | | | | | |
| 53 | Portfolio construction | `portfolio-construction` (includes asset allocation) | 10 | Complete | 1 | No | Pass |
| 54 | Position sizing | `position-sizing` (includes position risk, maximum position size and stop-loss sizing), with `volatility-targeting` and `gap-risk` | 10 | Complete | 1 | Yes | Pass |
| 55 | Portfolio optimization | `portfolio-optimization` | 10 | Complete | 1 | No | Pass |
| 56 | Risk budgeting | `risk-budgeting` (uses the contributions of `portfolio-risk-decomposition`) | 10 | Complete | 1 | Yes | Pass |
| 57 | Portfolio stress testing | `portfolio-stress-testing` (includes scenario analysis and reverse stress tests) | 10 | Complete | 1 | Yes | Pass |
| 58 | Drawdown analysis | `drawdown-analysis` (episodes, causes, plausible ranges; uses the definitions in `risk-adjusted-performance`) | 10 | Complete | 1 | Yes | Pass |
| 59 | Exposure and concentration analysis | `exposure-concentration` (sector, asset, issuer and currency exposure; concentration; holdings-based factor characteristics), with `correlation-risk` | 10 | Complete | 1 | Yes | Pass |
| 60 | Portfolio performance attribution | `performance-attribution` (includes benchmark comparison and active share) | 10 | Complete | 1 | No | Pass |

Summary: 60 Complete, 0 Partial, 0 Missing, 0 Needs revision. Before the
fixes in milestone 13, 15 area skills were *Needs revision* (see
"Catalogue review" below). 32 of the 60 areas have a worked example. The
portability review (milestone 14) passes for all 60; before it, 10 passed.
None has had an independent human review, and no platform has been tested.
The milestone-15 audit (below) found no area that needs a status change.

Worked examples so far: `examples/market-data/` (audit, split and dividend
adjustment, weekly resampling); `examples/technical-analysis/` (RSI, ATR,
Donchian); `examples/quantitative-analysis/` (performance and risk profile,
portfolio risk contribution); `examples/strategy-research/` (moving-average
crossover from hypothesis to disposition); `examples/backtesting/` (breakout
ledger with a gapped stop); `examples/statistical-validation/` (the best of
eight no-skill variants, taken through every validation test and an audit);
`examples/company-research/` (a synthetic company from statements to thesis);
`examples/macro-analysis/` (one growth rule on first-release and latest-vintage
data); `examples/news-and-sentiment/` (a takeover rumour verified before any
event analysis); `examples/portfolio-analysis/` (a "balanced" three-fund
portfolio through risk budget, stress test and limit check);
`examples/research-coordination/` (a "should I trade this?" request
coordinated through four roles by one assistant); `examples/paper-trading/`
(a paper breakout trade planned, monitored, gapped through its stop and
reviewed).

## Other content

| Content | Planned count | Milestone | Status |
|---|---|---|---|
| Quantitative skills outside the 60 areas: `return-calculation`, `volatility-estimation`, `correlation-beta-analysis`, `risk-adjusted-performance`, `var-cvar-estimation`, `portfolio-risk-decomposition` | 6 | 4 | Complete |
| `multi-timeframe-analysis` (technical; complements area 6) | 1 | 4 | Complete |
| Strategy-research skills outside the 60 areas: `strategy-ideation`, `strategy-rule-specification`, `strategy-comparison`, `parameter-research`, `strategy-regime-analysis`, `strategy-robustness-assessment`, `strategy-rejection`, `strategy-documentation` | 8 | 5 | Complete |
| Strategy definitions (status *Defined*; none tested) | 20 across 10 families | 5 | Drafted |
| Backtesting skills outside the 60 areas: `execution-assumptions`, `slippage-spread-modelling`, `backtest-accounting-review`, `benchmark-selection`, `backtest-reporting` | 5 | 6 | Complete |
| Statistical-validation skills outside the 60 areas: `bootstrap-confidence-intervals`, `permutation-testing`, `multiple-testing-adjustment` (with the Deflated Sharpe Ratio), `backtest-overfitting-probability`, `factor-exposure-analysis` | 5 | 7 | Complete |
| Specialist roles in `agents/` | 14 | 11 | Drafted |
| Coordinator skills: `trading-research-coordinator`, `investment-research-coordinator` (category `research-coordination`) | 2 | 11 | Complete |
| Paper-trading skills: `paper-trade-planning` (planning, hypothetical order documentation, entry and exit rationale), `risk-reward-scenarios`, `paper-position-monitoring`, `trade-journaling`, `trade-review` (with rule compliance and lessons learned), `paper-trading-performance` (with trade-level attribution) | 6 | 12 | Complete |
| Reporting skills: `research-report-writing` (all twelve report types), `research-audit` | 2 | 12 | Complete |
| Knowledge-management skills: `research-journal` (with the rejected-ideas log), `hypothesis-tracking`, `evidence-ledger`, `forecast-outcome-review`, `research-decision-review`. Strategy versions reuse `strategy-documentation` | 5 | 12 | Complete |
| Fundamental skills outside the 60 areas: `profitability-efficiency-analysis`, `leverage-liquidity-analysis`, `capital-allocation`, `management-governance` | 4 | 8 | Complete |
| `market-sizing` (fundamental; market definition, TAM/SAM/SOM, bottom-up and top-down cross-check, implied share of a forecast). Added after the final audit at a user's request; self-checked only (structure script, worked example recomputed), not covered by the milestone-15 audit | 1 | after 15 | Drafted |
| Portfolio and risk skills outside the 60 areas: `rebalancing`, `liquidity-risk`, `leverage-risk`, `counterparty-risk`, `model-risk`, `risk-limits` (and `volatility-targeting`, `gap-risk`, `correlation-risk`, which support areas 54 and 59) | 9 | 10 | Complete |
| Macro and news skills that support an area rather than own one: `business-cycle-analysis`, `credit-liquidity-conditions` (area 43), `source-verification` (area 49), `event-impact-scenarios` (area 52) | 4 | 9 | Complete |
| Report templates: `market-analysis`, `technical-analysis`, `strategy-research`, `backtest-report`, `statistical-validation`, `company-research`, `macro-outlook`, `portfolio-report`, `risk-report`, `investment-thesis`, `trade-journal`, `research-audit` | 12 (one per report type) | 8, 12 | Drafted |

## Catalogue review (milestone 13)

Date 2026-12-21. Reviewer: the same AI assistant that wrote the skills, as a
separate pass; this is a self-review, not the independent review of
milestone 15.

**Method.** Every one of the 114 `SKILL.md` files was checked by text search
for: frontmatter rules; all standard sections; a stop-and-ask condition in
the workflow; data labels; references that exist and are used; links
outside the skill folder; skill names that do not exist; vendor or tool
names; and explicit no-file, no-code and no-browsing paths. Thirty-five
pairs of near-neighbour skills were checked for pointers to each other and
for overlapping scope. The workflows of the 15 skills that failed a check,
the Methods sections of the five with no decision table, and all 13
milestone-12 skills were read in full. Conventions shared across skills
were compared: disposition names, annualisation, minimum trade counts,
expectancy and per-unit risk. Not every `SKILL.md` was read end to end.

| Category | Skills | Complete | Revised in this milestone | With a worked example | Portability pre-check passes (before milestone 14) |
|---|---|---|---|---|---|
| market-data | 9 | 9 | 1 (link) | 3 | 1 |
| technical-analysis | 9 | 9 | 9 (8 stop conditions, 1 link) | 4 | 0 |
| quantitative-analysis | 7 | 7 | 7 (stop conditions) | 6 | 0 |
| strategy-research | 11 | 11 | 5 (links) | 6 | 2 |
| backtesting | 9 | 9 | 1 (link) | 6 | 3 |
| statistical-validation | 10 | 10 | 2 (links) | 9 | 1 |
| fundamental-analysis | 13 | 13 | 0 | 8 | 2 |
| macro-analysis | 8 | 8 | 0 | 3 | 0 |
| news-and-sentiment | 6 | 6 | 1 (link) | 3 | 0 |
| portfolio-management | 7 | 7 | 0 | 2 | 0 |
| risk-management | 10 | 10 | 1 (link) | 4 | 0 |
| research-coordination | 2 | 2 | 0 | 1 | 1 |
| paper-trading | 6 | 6 | 1 (contradiction) | 6 | 6 |
| research-reporting | 2 | 2 | 0 | 0 | 2 |
| knowledge-management | 5 | 5 | 0 | 0 | 5 |
| **Total** | **114** | **114** | **28** | **61** | **23** |

**Findings and fixes**

1. *Needs revision, fixed:* 15 skills (all seven quantitative-analysis
   skills and eight technical-analysis skills, written in milestone 4
   before the stop-and-ask rule was applied) had no condition in their
   workflow for stopping to ask the user. Each now has one specific to its
   data (minimum bars or observations, unadjusted prices, unknown
   annualisation, missing benchmark, non-linear positions). Minor version
   bumps to 0.2.0.
2. *Missing cross-links, fixed:* 14 skills did not point to a near
   neighbour that points to them, mostly because the neighbour was written
   later (for example `strategy-hypothesis` → `hypothesis-tracking`,
   `position-sizing` → `risk-reward-scenarios`, `signal-evaluation` ↔
   `technical-indicator-analysis`, `strategy-comparison` ↔
   `strategy-robustness-assessment`). Patch bumps.
3. *Contradiction, resolved:* `paper-trade-planning` sized with costs inside
   per-unit risk while its workflow text and `position-sizing` used stop
   distance only. The workflow now states the cost-inclusive default and
   asks the assistant to say which formula was used (0.1.1).
4. *Duplication:* none found that justifies merging. The closest pairs have
   distinct jobs that their descriptions state: `volatility-analysis` reads
   a chart, `volatility-estimation` chooses and qualifies an estimator;
   `correlation-beta-analysis` measures, `correlation-risk` asks what
   happens when correlations rise; `parameter-research` plans and reads a
   grid, `parameter-sensitivity` tests one chosen setting;
   `backtest-audit` is the specialised case of `research-audit`;
   `strategy-documentation` records one strategy, `research-journal` all
   research. No skill was added: every area already had one, and the build
   plan asks not to inflate the catalogue.
5. *Consistent across skills:* disposition names (`strategy-robustness-assessment`,
   `backtest-audit`), the seven data labels, annualisation by √P with P
   stated, and the "about 30 trades" threshold.
6. *Left for milestone 14, now resolved:* 91 skills did not state all three
   capability fallbacks explicitly by this text search. On reading, 87
   lacked at least one (some phrases were only split across lines); all were
   fixed in milestone 14.
7. *Examples:* 61 skills appear in a worked example; 53 do not, including
   all research-reporting and knowledge-management skills. Examples are not
   required for every skill; gap 22 lists the most useful additions.

## Final audit (milestone 15)

Date 2026-12-21. Reviewer: an AI assistant in a separate session, acting as
the principal reviewer of build prompt 15 and assuming the earlier work could
be wrong. It is the same kind of assistant that wrote the bundle, so this is
**not** the independent human review that `CONTRIBUTING.md` requires before
any content reaches version 1.0.0.

### Verdict: Ready with documented limitations

No safety problem, no formula error, no invented citation and no software
infrastructure was found. The defects were missing labels and citation
details, all fixed. The bundle can be published as a research bundle at
version 0.15.0, provided the limitations below stay visible. Every item
stays below 1.0.0.

### What was checked, and how

| Area of prompt 15 | Method | Result |
|---|---|---|
| Structure of all 114 skills | Script (not part of the bundle): frontmatter fields and position, `name` = folder, description length, line count, version string, reference files exist and are used, every Markdown link resolves, backticked skill names exist | All pass. One unresolved link is a deliberate `<placeholder>` in `authoring/strategy-template.md` |
| Content quality | Standard sections present in all 114 skills (9 sections each); the shortest skill (`market-structure-analysis`, 125 lines) read in full; Output and quality sections of 9 more; one template (`risk-report`) read; role files counted for skill references (7 to 24 each) | Workflows are specific, with stop-and-ask conditions and defined outputs. None is a prompt fragment. Roles name skills instead of restating them |
| Quantitative correctness | 34 reference files with formulas read (27 in full; seven technical-indicator files at their formula sections only): returns, annualisation, volatility (sample, EWMA, range-based), correlation, beta and alpha with standard errors, drawdown, Sharpe (with the Lo standard error), Sortino, Calmar, tracking error, VaR/CVaR, Jarque-Bera, Ljung-Box, risk contribution, backtest metrics, return alignment, spread and impact estimators, Deflated Sharpe Ratio, CSCV, block bootstrap, RSI, MACD, stochastic, ATR, ADX/DMI, moving averages, Bollinger, Keltner/Donchian, VWAP, OBV/MFI/CMF, relative volume, DCF, EV bridge, ratios, credit metrics, Brinson attribution, allocation and caps, two-asset minimum variance, sizing and Kelly, concentration, yield-curve measures | Every formula matches its standard definition. Every worked number in those files was recomputed (Deflated Sharpe table by script) and agrees to the rounding shown |
| Worked examples | `examples/quantitative-analysis/performance-risk-synthetic.md` recomputed from its own data by script: all 21 figures match (cumulative return, CAGR, volatility, Sharpe and interval, both Sortinos, drawdown, Calmar, beta and alpha with errors, correlation, tracking error, IR, both VaRs and CVaRs, skewness, kurtosis, Jarque-Bera, lag-1 autocorrelation). All 15 examples are labelled synthetic | Pass. The other 14 examples were not recomputed |
| Consistency across skills | Searched Sortino, √P annualisation, disposition names, trade-count thresholds | Consistent: one Sortino definition (all observations in the denominator), √P with P stated |
| Evidence and citations | About 50 published sources cited across references, skills and strategies checked for authors, year, journal, volume and pages against the reviewer's own knowledge (not looked up online); source-ranking, conflict, stale-data and data-label rules searched | No invented citation. Three were incomplete or not checkable (fixed, D5-D7). Two skills and one reference had no rule for conflicting sources (fixed, D3-D4). Every skill requires the seven data labels and has a stale-data rule |
| Financial safety | Searched for guarantee and profit wording, live-order, broker and API-key wording; checked PAPER labels in every paper-trading skill, the template and the example | No promise of returns; live trading appears only as out of scope or as user-reported trades. Two paper-trading skills had no PAPER label in their output and one had no PAPER/LIVE header (fixed, D1-D2) |
| Product boundary | Listed every file that is not Markdown; searched for install commands, package files, code and scripts | Only `LICENSE`. No installer, CLI, package, application, database, API-key dependency or execution system. No optional scripts exist |

### Defects found (most important first)

| # | Severity | File(s) | Evidence | Impact | Correction (done) |
|---|---|---|---|---|---|
| D1 | Medium | `skills/paper-trading/paper-position-monitoring/SKILL.md`, `skills/paper-trading/risk-reward-scenarios/SKILL.md` | Neither file contained "PAPER"; Output sections did not require the label (gap 20 asked for this check) | A copied-alone skill could produce a paper P&L update with nothing saying it is hypothetical | Output now headed **PAPER - hypothetical, no order sent** (risk-reward: or "Hypothetical scenarios - not a forecast"); 0.1.1 |
| D2 | Low | `skills/paper-trading/trade-review/SKILL.md` | Output said "trade ID and label" without saying which labels | Paper and user-reported live reviews could look alike | Output headed PAPER or **LIVE - user-reported, not verified**; 0.1.1 |
| D3 | Low | `skills/fundamental-analysis/dcf-valuation/SKILL.md`, `skills/fundamental-analysis/capital-allocation/SKILL.md` | No rule for conflicting sources | When copied alone, conflicting inputs could be silently picked or averaged | Quality controls now say to state both, say which was used, and never average; 0.1.2 |
| D4 | Low | `skills/fundamental-analysis/company-overview/references/source-hierarchy.md` | The rule for disagreeing sources was only in the skill, not in the reference that ranks sources | Readers of the reference alone missed it | Added "When sources disagree"; reference 0.1.1, skill 0.1.2 |
| D5 | Low | `skills/portfolio-management/performance-attribution/references/brinson-attribution.md` | Uses the Brinson-Fachler allocation term but cited only Brinson, Hood and Beebower (1986) | Method attributed to the wrong paper | Added Brinson and Fachler (1985); reference 0.1.1, skill 0.1.3 |
| D6 | Low | `skills/fundamental-analysis/competitive-positioning/SKILL.md` | Porter cited with reprint pages (1989, 133-143) that could not be checked | A citation detail that might be wrong | Replaced with the original article, *HBR* 57(2), 137-145 (1979); 0.1.2 |
| D7 | Low | `skills/statistical-validation/backtest-overfitting-probability/references/cscv-procedure.md` | Journal named without volume or pages | Harder to verify | Added 20(4), 39-69; reference 0.1.1, skill 0.1.2 |
| D8 | Low | `CONTRIBUTING.md` | No content rule for conflicting evidence or paper labels; no release audit step | Future contributions could reintroduce D1-D4 | Rules added to section 2; release audit added to section 7 |

### Known limitations (not fixed; must stay visible)

| # | Severity for release | Limitation | What would close it |
|---|---|---|---|
| L1 | High | No independent human review. Everything, including this audit, was written or checked by AI assistants | A named person reviews with `authoring/skill-review-checklist.md`; only then can items reach 1.0.0 |
| L2 | High | No platform tested (COMPATIBILITY.md) | A person with access runs the checks listed there |
| L3 | Medium | Not every `SKILL.md` was read end to end in this audit; checks were by script and search, with one skill read in full, sections of nine more, and 34 references. Reference files without formulas (bias checklist, red flags, scenario design, limit policy, macro and news methods, market-data references, strategy family cards) were not read in full | A full read during the human review (L1) |
| L4 | Medium | 14 of 15 worked examples and the three-alignment table in `return-alignment.md` were not recomputed | Recompute each before 1.0.0 |
| L5 | Resolved | The working copy was not a Git repository, though the release checklist expects one named `trading-research-skills` | Done 2026-12-21: local repository initialised and tagged `v0.15.0`. Not yet pushed to a public host |
| L6 | Medium | Skills sit in category folders, which no platform documents as discovered; users must copy the inner folder (README and COMPATIBILITY say so) | Platform testing (L2) |
| L7 | Low | All 20 strategies are *Defined*, none tested; no strategy can reach *Provisionally robust* without an independent audit (gap 7) | Independent backtests and audits |
| L8 | Low | Citations were checked from the reviewer's knowledge, not against the publishers' records | Look each up before 1.0.0 |
| L9 | Low | Gaps 13 (look-through concentration limit), 22 (areas without examples) and 25 (Claude Code page partly read) remain open | See those gaps |

### Release checklist (build plan)

| Item | Status |
|---|---|
| Repository named `trading-research-skills` | Yes: local Git repository, tagged `v0.15.0`; not yet published |
| README describes a pure AI skills bundle | Yes |
| No installer, CLI, package or application | Yes (only Markdown and `LICENSE`) |
| Each genuine skill has a `SKILL.md` | Yes, 114 |
| Strategies and roles separate from skills | Yes |
| References and templates linked correctly | Yes (script check) |
| Examples distinguish synthetic from real data | Yes, all 15 synthetic and labelled |
| No mandatory API key; no separate LLM key | Yes |
| Skills say what to do without browsing or code execution | Yes, all 114 |
| Data provenance and freshness addressed | Yes |
| Backtesting limitations and statistical uncertainty explicit | Yes |
| No profitability guarantees or unsupported claims | Yes |
| Compatibility claims evidence-based | Yes; nothing marked tested |
| Independent content and safety review completed | **No:** AI review only (L1) |

## Known gaps in the build plan

1. Resolved in milestone 10. Area 55 (portfolio optimization) was in the
   60-area list but not in Prompt 10; `portfolio-optimization` was written
   anyway. (Area 26, signal evaluation, had the same gap and was written in
   milestone 5.)
2. Resolved in milestone 11. The structure listed 9 roles; Prompt 11 asked
   for 14. All 14 exist. Folder names: `quant-researcher` (Quantitative
   Researcher) and `news-event-researcher` (News and Event Researcher).
3. Resolved in milestones 11 and 12: coordinator skills sit in
   `skills/research-coordination/`, and knowledge-management skills in a new
   category, `skills/knowledge-management/`, because a journal, register or
   ledger is kept over time rather than written once as a report.
4. Resolved in milestone 12: one template per report type, twelve in all
   (the structure listed seven). `backtest-report` follows the Output
   section of `backtest-reporting`; `macro-outlook` follows
   `business-cycle-analysis`, `market-regime-analysis` and
   `event-impact-scenarios` (gap 10); `portfolio-report` and `risk-report`
   follow `exposure-concentration`, `portfolio-stress-testing` and
   `risk-limits` (gap 14).
5. Resolved in milestone 7. Prompts 6 and 7 overlap: out-of-sample,
   walk-forward (rolling and expanding) and parameter sensitivity were written
   once, in milestone 6. Milestone 7 added the other items as seven skills.
   The Deflated Sharpe Ratio sits inside `multiple-testing-adjustment` rather
   than in a skill of its own, because it is one way of correcting for trials.
   Regime-specific performance was already covered by
   `strategy-regime-analysis`, and benchmark choice by `benchmark-selection`.
6. Resolved in milestone 10. Prompt 10's portfolio "factor exposure" reuses
   `factor-exposure-analysis` (returns-based) and adds holdings-based style
   characteristics to `exposure-concentration`, not a new skill.
7. `backtest-audit` caps its disposition when the audit is not independent.
   Everything in the bundle so far was written and self-reviewed by one AI
   assistant, so no strategy can yet reach *Provisionally robust*, and no
   skill can reach version 1.0.0 before the independent review planned for
   milestone 15.
8. Prompt 8 lists 16 skill areas; milestone 8 wrote 13 skills. The income
   statement, balance sheet and cash-flow statement share one skill,
   `financial-statement-analysis`, because its linkage checks need all three
   (each statement's detail is in its reference file). Valuation multiples and
   comparable-company analysis share `valuation-multiples`, because comparing
   peers is how multiples are read. `revenue-earnings-analysis` points to
   `earnings-event-research`, created in milestone 9 under that name.
9. Prompt 9 lists 19 skill areas; milestone 9 wrote 14 skills. Inflation,
   employment and growth share `macro-indicator-analysis`, because each release
   is read with the same steps (transformations, surprise, revisions, release
   vintages); each domain's measures sit in its own reference file. Interest
   rates and yield curves share `rates-yield-curve`; currencies and commodities
   share `currency-commodity-analysis` (one reference each); credit conditions
   and financial liquidity share `credit-liquidity-conditions`, which reports
   the three kinds of liquidity separately. Business cycle, source verification
   and event-impact scenarios have skills of their own.
10. Resolved in milestone 12: `templates/macro-outlook.md` and
   `templates/market-analysis.md` exist (see gap 4).
11. Resolved in milestone 14: every macro and news skill states its
   no-browsing path, and now also its no-file path. They still depend most on
   current data the bundle does not supply.
12. Prompt 10 lists 26 skill areas; milestone 10 wrote 17 skills. Merged:
   asset allocation into `portfolio-construction`; scenario analysis into
   `portfolio-stress-testing`; benchmark comparison into
   `performance-attribution` (benchmark choice stays in `benchmark-selection`);
   correlation analysis and correlation risk into `correlation-risk`;
   concentration analysis, concentration risk, sector and asset exposure and
   holdings-based factor exposure into `exposure-concentration`; position
   risk, maximum position size and stop-loss sizing into `position-sizing`.
   Portfolio-level risk limits became `risk-limits`, whose policy template
   points to the skill that computes each measure.
13. `risk-limits` gives illustrative thresholds only. The example in
   `examples/portfolio-analysis/` shows that an effective-number-of-holdings
   limit misleads for a portfolio of funds; the template should gain a
   look-through version of that limit after independent review.
14. Resolved in milestone 12: `templates/portfolio-report.md` and
   `templates/risk-report.md` exist (see gap 4).
15. Roles and coordinators name skills that a user may not have installed,
   because skills are copied one folder at a time. Each coordinator's routing
   table gives every skill's purpose in one line as a fallback, and both
   coordinators say when a specialised skill was not used. Milestone 14
   found that this was not true (25 of 54 and 20 of 43 routed skills had a
   purpose line) and completed both tables. A coordinator installed alone
   has still not been run (COMPATIBILITY.md, unverified assumptions).
16. Every "review pass" in roles and coordinators is the same assistant
   reading its own work again. The content says so each time; it is weaker
   than the independent review planned for milestone 15.
17. Resolved in milestone 12: the Research Report Writer role (0.1.1) uses
   all twelve templates through `research-report-writing`, and the Research
   Critic role uses `research-audit`.
18. Prompt 12 lists 10 paper-trading workflows; milestone 12 wrote 6 skills.
   Planning, hypothetical order documentation and entry and exit rationale
   share `paper-trade-planning`, because all three must be written together
   before entry and frozen. Trade review, rule-compliance review and
   lessons learned share `trade-review`. "Performance attribution" for
   paper trades is trade-level (planned move, slippage, gaps, costs,
   deviations) in `paper-trading-performance`; portfolio-versus-benchmark
   attribution stays in `performance-attribution`.
19. Prompt 12 lists 7 knowledge-management workflows; milestone 12 wrote 5
   skills. Recording strategy versions was already covered by
   `strategy-documentation` (version table and evidence log), so no second
   skill was written. Documenting rejected ideas is the rejected-ideas log in
   `research-journal`; a formally specified strategy still gets a record
   from `strategy-rejection`.
20. Paper-trading skills treat the user's supplied bars as the only prices.
   Fill conventions are adverse when bar data are ambiguous, which can
   overstate losses slightly; real fills (queue position, partial fills,
   market impact) are not modelled. Milestone 15 checked that every
   paper-trading output carries the PAPER label; two did not and one lacked
   a PAPER/LIVE header (fixed, D1-D2). None implies an order was sent.
21. Knowledge-management skills keep their records in documents the user
   saves. Without file access the assistant outputs entries for the user to
   append and asks for the latest copy next session. Milestone 14 confirmed
   that every one says so; it has not been run on a platform.
22. Areas without a worked example (milestone 13 review): market-data areas
   1, 2, 4, 7, 8; technical areas 10, 14, 15, 16; strategy families other
   than trend-following and breakout; backtesting areas 28, 30, 32;
   fundamental areas 36, 41; macro areas 44-47; news areas 50, 51;
   portfolio areas 53, 55, 60. The most useful additions are probably a
   transaction-cost example (area 30) and a forecast-scoring example for
   `forecast-outcome-review`. Examples are optional, so this does not block
   any status.
23. The milestone-13 review was a self-review with text-search checks and
   targeted reading, not a full read of every skill. Milestone 15 did not read
   every skill in full either (L3); that remains for the human review.
24. No platform has been tested (milestone 14). Open questions for testing,
   listed in COMPATIBILITY.md: whether category folders are discovered,
   whether Codex accepts `license` and `metadata`, whether skills are picked
   up in Codex 0.176.0 and later, which omit descriptions from the initial
   list by default, and whether a coordinator works alone. Testing needs a
   person with access to each platform; this bundle cannot claim it.
25. The milestone-14 portability review was content-only and done by the
   assistant that wrote the bundle. The Claude Code documentation page was
   long and part of it was read only as a summary; re-read it in full before
   release. Milestone 15 re-read it: about 40,000 of 110,000 characters in
   full, the rest as a summary. Narrowed, not closed.
