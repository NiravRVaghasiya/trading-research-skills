# Changelog

All notable changes are recorded here. The project uses
[Semantic Versioning](https://semver.org/) as described in
[CONTRIBUTING.md](CONTRIBUTING.md#6-versioning).

## [Unreleased]

## [0.16.0] - 2026-12-21

Adds one skill, `market-sizing`, after the final audit. The 0.15.0 audit
verdict (ready with documented limitations) still applies to the rest of the
bundle; the new skill was self-checked only.

### Added
- `market-sizing` 0.1.0 in `skills/fundamental-analysis/`: defines the market
  precisely, estimates it bottom-up and top-down and cross-checks the two,
  narrows TAM to SAM and SOM, splits growth into volume and price, ranks
  inputs by sensitivity and checks a company forecast against the market
  share it implies. Reference `sizing-methods.md` with a synthetic worked
  example (numbers recomputed). Not covered by the milestone-15 audit.

### Changed
- Linked `market-sizing` from `competitive-positioning` 0.1.3 (which
  previously sent market sizing nowhere), `revenue-earnings-analysis` 0.1.3,
  the Fundamental Analyst role 0.1.1 and `investment-research-coordinator`
  0.2.2 (new routing row and fallback purpose line).
- `README.md`: 115 skills; market sizing added to the example requests and
  the skill finder.

## [0.15.0] - 2026-12-21

Final content, research and safety audit (build prompt 15). Verdict:
**ready with documented limitations.** The audit was a separate AI review
pass, not an independent human review, so nothing reaches 1.0.0. Full
method, the eight defects and nine open limitations are in
[ROADMAP.md](ROADMAP.md#final-audit-milestone-15).

### Fixed
- Paper-trading labels: `paper-position-monitoring` 0.1.1 and
  `risk-reward-scenarios` 0.1.1 now head their output **PAPER -
  hypothetical, no order sent** (risk-reward scenarios for a trade that is
  not a paper trade: "Hypothetical scenarios - not a forecast");
  `trade-review` 0.1.1 heads each review PAPER or **LIVE - user-reported,
  not verified**.
- Conflicting sources: `dcf-valuation` 0.1.2 and `capital-allocation` 0.1.2
  say to report both figures, say which was used, and never average them;
  `company-overview` 0.1.2's source-hierarchy reference (0.1.1) gains a
  "When sources disagree" section.
- Citations: `performance-attribution` 0.1.3 cites Brinson and Fachler
  (1985) for the allocation term it uses (reference 0.1.1);
  `competitive-positioning` 0.1.2 cites Porter's original *HBR* article
  instead of an unverifiable reprint; `backtest-overfitting-probability`
  0.1.2 gives the CSCV paper's volume and pages (reference 0.1.1).

### Removed
- `trading-research-skills-build-prompts.md`, the plan used to build the
  bundle. It is not part of the bundle; it remains in the Git history (commit
  e685b5b). `ROADMAP.md` says where its prompt numbers come from.

### Changed
- `README.md`: redesigned with badges, at-a-glance counts, a quick start,
  install steps for each documented assistant (with tested copy commands for
  PowerShell and bash), example requests and a "which skill do I need"
  table. Status is now v0.15.0, ready with documented limitations, and the
  main limits stay visible.
- `CONTRIBUTING.md`: content rules for conflicting evidence and PAPER/LIVE
  labels; a release audit step before each release.
- `COMPATIBILITY.md`: milestone-15 re-check of the structural rules and a
  re-read of the Claude Code skills page (uploads outside Claude Code accept
  only six frontmatter keys, and this bundle uses only keys from that set).
  No platform tested; every status unchanged.
- `ROADMAP.md`: milestone 15 done; new "Final audit" section with the
  verdict, what was checked, the prioritised defect list, known limitations
  and the release checklist; gaps 20, 23 and 25 updated.

## [0.14.0] - 2026-12-21

### Changed
- `COMPATIBILITY.md` rewritten after a content portability review against
  build prompt 14 and a re-read of each platform's documentation: per
  platform, the skill convention, documented support, features required,
  known limitations, verification status (none tested) and review date.
  Codex's documented skill folder is now `.agents/skills` (the earlier
  `.codex/skills` is no longer documented); its docs moved to
  learn.chatgpt.com. The ChatGPT desktop app is listed as documented, not
  tested.
- 87 skills gained explicit "Data requirements and alternatives" lines for
  a missing capability, each specific to its data (patch bumps): 62 for no
  file access, 47 for no browsing, 8 for no code execution. Every skill now
  states all three.
- `multi-timeframe-analysis` 0.3.0 gives simplified trend, momentum and
  volatility readings of its own when the skills it names are not installed.
- `trading-research-coordinator` and `investment-research-coordinator`
  0.2.1: the fallback purpose tables now cover every skill each routing
  table names (previously 25 of 54 and 20 of 43).
- `ROADMAP.md`: milestone 14 done; the coverage matrix's portability column
  now records the review (60 of 60 pass, content only); gaps 11, 15 and 21
  updated, gaps 24-25 added.

## [0.13.0] - 2026-12-21

### Changed
- Catalogue review of all 114 skills against the completion rules of build
  prompt 13 (self-review). `ROADMAP.md` has a new coverage matrix with
  status, reference count, example and a portability pre-check for each of
  the 60 areas (60 Complete), and a catalogue review section with the
  method, per-category results and findings.
- Workflows gained a specific stop-and-ask condition (minor bumps to
  0.2.0): `return-calculation`, `volatility-estimation`,
  `correlation-beta-analysis`, `risk-adjusted-performance`,
  `var-cvar-estimation`, `return-distribution-analysis`,
  `portfolio-risk-decomposition`, `trend-analysis`, `momentum-analysis`,
  `volatility-analysis`, `volume-analysis`, `price-action-analysis`,
  `support-resistance-research`, `market-structure-analysis`,
  `multi-timeframe-analysis`.
- Related sections now point to near-neighbour skills written later (patch
  bumps): `multi-timeframe-data`, `technical-indicator-analysis`,
  `signal-evaluation`, `strategy-hypothesis`, `strategy-rejection`,
  `strategy-comparison`, `strategy-robustness-assessment`,
  `backtest-reporting`, `backtest-audit`, `factor-exposure-analysis`,
  `source-verification`, `position-sizing` (plus the two quantitative
  skills above).

### Fixed
- `paper-trade-planning` 0.1.1: the sizing step now matches its own Methods
  table (per-unit risk includes assumed costs by default) and asks the
  assistant to say whether that or the stop-distance-only formula of
  `position-sizing` was used.

## [0.12.0] - 2026-12-21

### Added
- Paper-trading skills in `skills/paper-trading/` (all v0.1.0, drafted and
  self-reviewed): `paper-trade-planning` (with a hypothetical order ticket
  and fill conventions reference), `risk-reward-scenarios`,
  `paper-position-monitoring` (with bar-by-bar fill rules),
  `trade-journaling`, `trade-review`, `paper-trading-performance`. Every
  paper record is labelled PAPER - hypothetical, no order sent; paper and
  user-reported live trades are never combined.
- Reporting skills in `skills/research-reporting/` (v0.1.0):
  `research-report-writing` (with a reference listing the sections of all
  twelve report types) and `research-audit`.
- New skill category `skills/knowledge-management/` (v0.1.0):
  `research-journal` (with a rejected-ideas log), `hypothesis-tracking`,
  `evidence-ledger`, `forecast-outcome-review`, `research-decision-review`.
  All keep records in plain documents; no database or application.
- Ten report templates: `market-analysis`, `technical-analysis`,
  `strategy-research`, `backtest-report`, `statistical-validation`,
  `macro-outlook`, `portfolio-report`, `risk-report`, `trade-journal`,
  `research-audit` (twelve in all).
- `examples/paper-trading/breakout-gap-through-stop-synthetic.md`: a paper
  breakout trade that follows its plan and still loses 1.59R when it gaps
  through the stop, with the loss attributed and lessons typed.

### Changed
- `trading-research-coordinator` and `investment-research-coordinator` 0.2.0:
  routing rows for paper trading, reports, audits, journals, forecasts and
  evidence, and fallback purposes for the new skills.
- Research Report Writer role 0.1.1 uses all twelve templates through
  `research-report-writing`; Research Critic role 0.1.1 uses
  `research-audit`.
- `performance-attribution` 0.1.1 and `strategy-documentation` 0.1.1 name
  the new skills they hand off to; `backtest-reporting` 0.1.2 points to
  `templates/backtest-report.md`.
- `skills/README.md` adds the `knowledge-management` category;
  `templates/README.md` lists all twelve templates; `examples/README.md`
  adds the `paper-trading` area.

## [0.11.0] - 2026-12-20

### Added
- Fourteen specialist roles in `agents/` (all v0.1.0, drafted and
  self-reviewed): Data Quality Analyst, Technical Analyst, Quantitative
  Researcher, Strategy Researcher, Backtest Auditor, Market Regime Analyst,
  Fundamental Analyst, Investment Thesis Reviewer, Macro Analyst, News and
  Event Researcher, Portfolio Manager, Risk Manager, Research Critic and
  Research Report Writer. Each points to skills by name, asks only
  questions that change the result, and works as a single-assistant
  workflow.
- New skill category `skills/research-coordination/` with
  `trading-research-coordinator` and `investment-research-coordinator` (both
  v0.1.0, each with a routing table that also gives each skill's purpose as a
  fallback when the skill is not installed).
- `examples/research-coordination/rsi-rule-request-synthetic.md`: a "should I
  trade this?" request coordinated through four roles by one assistant,
  ending at *Insufficient evidence* after the trial count is applied.

### Changed
- `data-quality-audit` 0.2.3 points to the Data Quality Analyst role, which
  now exists.
- `skills/README.md` adds the `research-coordination` category;
  `agents/README.md` lists the roles; `examples/README.md` lists the new area.

## [0.10.0] - 2026-12-20

### Added
- Portfolio-management skills in `skills/portfolio-management/` (all v0.1.0,
  drafted and self-reviewed): `portfolio-construction` (with asset
  allocation and a reference on allocation methods), `portfolio-optimization`
  (with a reference on estimation error), `risk-budgeting`, `rebalancing`,
  `portfolio-stress-testing` (scenario analysis and stress tests, with a
  scenario-design reference), `drawdown-analysis`, `performance-attribution`
  (with benchmark comparison and a Brinson reference).
- Risk-management skills in `skills/risk-management/` (all v0.1.0):
  `position-sizing` (position risk, maximum size and stop-loss sizing, with a
  sizing-methods reference), `volatility-targeting`, `exposure-concentration`
  (sector, asset, issuer and currency exposure and concentration, with a
  measures reference), `correlation-risk`, `gap-risk`, `liquidity-risk`,
  `leverage-risk`, `counterparty-risk`, `model-risk`, `risk-limits` (with an
  illustrative limit-policy template).
- Every portfolio and risk skill treats limits and objectives as the user's,
  labels default thresholds as illustrative, and separates measured from
  estimated exposure.
- `examples/portfolio-analysis/three-fund-risk-review-synthetic.md`: a
  "balanced" portfolio whose equities carry 91% of risk, stress-tested and
  checked against limits, with three limits *Not checked*.

### Changed
- Skills that pointed to "portfolio", "risk-management" or "portfolio
  construction" skills now name them (patch bumps): `investment-thesis`
  0.1.1, `portfolio-risk-decomposition`, `var-cvar-estimation`,
  `volatility-analysis` and `volume-analysis` 0.1.2, `business-cycle-analysis`
  and `event-impact-scenarios` 0.1.1.

## [0.9.0] - 2026-12-20

### Added
- Macro-analysis skills in `skills/macro-analysis/` (all v0.1.0, drafted and
  self-reviewed): `macro-indicator-analysis` (inflation, labour market and
  growth, with references on release dates and vintages and on each domain's
  measures), `central-bank-policy` (with policy tools and market-implied
  pricing), `rates-yield-curve` (with curve measures), `currency-commodity-analysis`
  (with currency and commodity driver references), `credit-liquidity-conditions`
  (with an indicator reference), `business-cycle-analysis`,
  `cross-asset-analysis`, `market-regime-analysis`.
- News-and-sentiment skills in `skills/news-and-sentiment/` (all v0.1.0):
  `news-research`, `source-verification` (with source tiers),
  `sentiment-analysis` (with sentiment measures), `earnings-event-research`
  (with an event-study method), `corporate-event-analysis`,
  `event-impact-scenarios`.
- Every macro skill uses figures as first published on their release date
  unless the purpose is descriptive; every news skill separates primary
  disclosures from reports and records publication and event times.
- `examples/macro-analysis/point-in-time-growth-synthetic.md`: one rule run on
  first-release and latest-vintage growth, disagreeing on three of eight dates.
- `examples/news-and-sentiment/takeover-rumour-synthetic.md`: six reports of
  a rumoured takeover verified, with no deal spread computed from unagreed terms.

### Changed
- `revenue-earnings-analysis` 0.1.1 and strategy `post-earnings-drift` 0.1.1
  point to `earnings-event-research`; `strategy-regime-analysis` 0.1.2 points
  to `market-regime-analysis`.
- `examples/README.md` lists the `macro-analysis` and `news-and-sentiment` areas.

## [0.8.0] - 2026-12-20

### Added
- Fundamental-analysis skills in `skills/fundamental-analysis/` (all v0.1.0,
  drafted and self-reviewed): `company-overview` (with a source hierarchy),
  `business-model-analysis`, `financial-statement-analysis` (with a standard
  statement layout), `revenue-earnings-analysis`,
  `profitability-efficiency-analysis` (with ratio definitions),
  `leverage-liquidity-analysis` (with credit metrics), `earnings-quality`
  (with a red-flag catalogue), `valuation-multiples` (with the
  enterprise-value bridge and peer selection), `dcf-valuation` (with DCF
  mechanics), `capital-allocation`, `management-governance`,
  `competitive-positioning`, `investment-thesis`.
- Every fundamental skill separates evidence types: reported fact, reported
  figure, calculated, assumption, forecast, interpretation and unknown.
- Report templates `templates/company-research.md` and
  `templates/investment-thesis.md`.
- `examples/company-research/synthetic-company-valuation.md`: a synthetic
  company from linked statements to a thesis, with a reverse DCF.

### Changed
- `data-quality-audit` 0.2.2 and `market-data-inspection` 0.1.1 point to
  `financial-statement-analysis` now that it exists.
- `templates/README.md` lists which templates exist.

## [0.7.0] - 2026-12-20

### Added
- Statistical-validation skills in `skills/statistical-validation/` (all
  v0.1.0, drafted and self-reviewed): `monte-carlo-robustness`,
  `bootstrap-confidence-intervals` (with a block-bootstrap reference),
  `permutation-testing`, `multiple-testing-adjustment` (with a Deflated Sharpe
  Ratio reference), `backtest-overfitting-probability` (with a CSCV reference),
  `factor-exposure-analysis` (with a factor-regression reference) and
  `backtest-audit` (with an eleven-area audit checklist).
- `examples/statistical-validation/best-of-eight-synthetic.md`: eight variants
  with no skill, the best taken through every test and an audit, ending at
  *Insufficient evidence*.

### Changed
- Skills that pointed to "statistical-validation skills" or "later factor
  skills" now name the new skills (patch bumps): `backtest-accounting-review`
  and `backtest-reporting` 0.1.1, `correlation-beta-analysis` and
  `risk-adjusted-performance` 0.1.2, `parameter-research`,
  `strategy-regime-analysis` and `strategy-robustness-assessment` 0.1.1;
  reference `best-of-many` 0.1.1.
- `examples/README.md` lists the `statistical-validation` area.

## [0.6.0] - 2026-12-20

### Added
- Backtesting skills in `skills/backtesting/` (all v0.1.0, drafted and
  self-reviewed): `backtest-design` (with a bias checklist),
  `vectorized-backtest`, `event-driven-backtest`, `execution-assumptions`,
  `transaction-cost-modelling`, `slippage-spread-modelling`,
  `backtest-accounting-review`, `benchmark-selection`, `backtest-reporting`
  (with metric definitions).
- First statistical-validation skills in `skills/statistical-validation/` (all
  v0.1.0): `out-of-sample-validation`, `walk-forward-validation` (rolling and
  expanding windows), `parameter-sensitivity`.
- `examples/backtesting/breakout-ledger-synthetic.md`: a bar-by-bar ledger with
  a gapped stop, reconciliation and report, on synthetic data.

## [0.5.0] - 2026-12-20

### Added
- Strategy-research skills in `skills/strategy-research/` (all v0.1.0,
  drafted and self-reviewed): `strategy-ideation`, `strategy-hypothesis`,
  `strategy-rule-specification`, `strategy-family-research`,
  `signal-evaluation`, `strategy-comparison`, `parameter-research`,
  `strategy-regime-analysis`, `strategy-robustness-assessment`,
  `strategy-rejection`, `strategy-documentation`.
- 20 strategy definitions across all 10 families in `strategies/` (all
  v0.1.0, status *Defined*: rules written, none tested), with a catalogue and
  shared timing, fill and cost conventions in `strategies/README.md`.
- `examples/strategy-research/sma-crossover-synthetic.md`: one idea taken from
  hypothesis to disposition on synthetic data.

### Fixed (review of milestones 1-4)
- 22 skills now state the full set of seven data labels instead of only
  "*Derived* labels"; patch versions bumped to 0.1.1
  (`data-quality-audit` to 0.2.1).
- Warm-up guidance made consistent: ATR's first value, ADX stabilisation
  (250+ bars for n = 14), and the Wilder/EMA equivalence note on seeds.
- Missing-session spreadsheet formula no longer requires a holiday range;
  note added on argument separators in decimal-comma locales.
- `risk-adjusted-performance`: Sortino and Sharpe compared on the same
  hurdle.
- `return-distribution-analysis`: explains why its outlier threshold differs
  from `data-quality-audit`.

## [0.4.0] - 2026-12-20

### Added
- Technical-analysis skills in `skills/technical-analysis/` (all v0.1.0,
  drafted and self-reviewed): `technical-indicator-analysis`,
  `trend-analysis`, `momentum-analysis`, `volatility-analysis`,
  `volume-analysis`, `price-action-analysis`, `support-resistance-research`,
  `market-structure-analysis`, `multi-timeframe-analysis`. Indicator cards
  (moving averages, ADX/DMI, RSI, MACD/PPO, stochastic, ROC, ATR, Bollinger
  Bands, Keltner and Donchian channels, relative volume, OBV/MFI/CMF, VWAP)
  live in the skill that uses them.
- Quantitative-analysis skills in `skills/quantitative-analysis/` (all
  v0.1.0): `return-calculation`, `volatility-estimation`,
  `correlation-beta-analysis`, `risk-adjusted-performance`,
  `var-cvar-estimation`, `portfolio-risk-decomposition`,
  `return-distribution-analysis`, each with a formula reference.
- Worked examples on synthetic data: `examples/technical-analysis/`
  (RSI, ATR, Donchian), `examples/quantitative-analysis/` (performance and
  risk profile; portfolio risk contribution).

### Changed
- Coverage matrix: areas 9-17 drafted; area 17 mapped to the new
  quantitative skills; notes added so milestone 10 reuses drawdown and
  risk-contribution content.

## [0.3.0] - 2026-12-20

### Added
- Market-data skill family in `skills/market-data/` (all v0.1.0, drafted and
  self-reviewed): `market-data-inspection`, `data-normalization`,
  `missing-data-analysis`, `timestamp-integrity`,
  `corporate-action-adjustments`, `multi-timeframe-data`,
  `market-calendar-sessions`, `data-provenance-freshness`, each with
  skill-local references where needed.
- `examples/market-data/` with three linked worked examples on synthetic
  data: data quality audit, split and dividend adjustment, weekly
  resampling with look-ahead-free alignment.

### Changed
- `data-quality-audit` 0.2.0: reuses an inspection profile when present;
  adds N/A as a check result; links to its sibling skills and example.

## [0.2.0] - 2026-12-20

### Added
- `authoring/` folder for contributors: skill, strategy, role, reference and
  worked-example templates, a review checklist, and the quality bar and
  progressive-disclosure rules.
- First skill: `skills/market-data/data-quality-audit` (v0.1.0, drafted and
  self-reviewed; not independently reviewed). Includes a check catalogue
  with default thresholds and spreadsheet formulas.

### Changed
- CONTRIBUTING.md review section now points to the full checklist in
  `authoring/`.
- Folder READMEs link to their templates instead of repeating them.
- Coverage matrix gains a **Drafted** status.

## [0.1.0] - 2026-12-20

Foundation milestone. No skills, strategies or roles are written yet.

### Added
- Product definition and boundaries (README.md).
- Content types and folder structure: `skills/`, `strategies/`, `agents/`,
  `references/`, `templates/`, `examples/`, each with a README defining that
  content type.
- Standard `SKILL.md` structure (skills/README.md).
- Contribution, review, naming, metadata, cross-reference and versioning
  rules (CONTRIBUTING.md).
- Platform compatibility notes based on documentation review only, not
  testing (COMPATIBILITY.md).
- Build roadmap and 60-area coverage matrix (ROADMAP.md).
- MIT licence.
