# Trading Research Skills

## Updated build prompts --- pure AI skills bundle

**Project name:** Trading Research Skills\
**Repository name:** `trading-research-skills`\
**Purpose:** A provider-independent collection of reusable AI skills for
quantitative trading, market analysis and investment research.

This document contains the complete build sequence for creating the
bundle from scratch using Claude Code, Codex or another compatible AI
coding assistant.

------------------------------------------------------------------------

# Product definition and non-negotiable boundaries

Trading Research Skills is a **skills bundle**, not an application,
platform, framework or developer toolkit.

Users add its skill folders to an AI assistant that supports compatible
skill conventions. The bundle provides reusable instructions, research
workflows, strategy definitions, specialist role instructions, reference
material, templates and examples.

## Explicitly out of scope

Do not build or include:

-   Installers or installation software.
-   A command-line interface (CLI).
-   A Python package or distributable software library.
-   A standalone application, web app, desktop app or server.
-   A database or database-management layer.
-   A mandatory local execution engine.
-   Platform account integrations or subscription management.
-   Autonomous live brokerage execution.
-   A proprietary LLM API integration or mandatory separate LLM API key.

Do not create `pyproject.toml`, package metadata, CLI entry points,
installer scripts, application launchers or similar
software-distribution infrastructure.

## What the bundle may contain

-   Skills, each with a `SKILL.md`.
-   Supporting reference documents.
-   Strategy definitions and parameter specifications.
-   Specialist agent/role instructions.
-   Research templates.
-   Worked examples.
-   Optional standalone scripts included inside a specific skill only
    when they materially improve a workflow.

Optional scripts are supporting assets, not a package or prerequisite. A
skill must explain how to complete its workflow when scripts are
unavailable, using the host assistant's available capabilities and
user-provided data.

## Operating principles

1.  **No mandatory API keys.** Core skills must be useful with
    user-provided information and files.
2.  **No separate LLM API key.** The user accesses the model through
    their existing supported AI assistant.
3.  **Provider independence.** Do not assume one AI vendor, model or
    proprietary runtime.
4.  **Data honesty.** Never invent prices, financial statements, news,
    citations, timestamps or market events.
5.  **Explicit data limitations.** Distinguish user-provided, retrieved,
    estimated, derived, stale, synthetic and unavailable data.
6.  **Research first.** The core bundle supports analysis, research,
    strategy design, historical evaluation and paper-trading
    workflows---not autonomous live trading.
7.  **No performance promises.** Never imply guaranteed returns or that
    a backtest proves future profitability.
8.  **Progressive disclosure.** Keep each `SKILL.md` focused. Put
    detailed methodologies in supporting references.
9.  **Modularity.** Skills, strategies, agents, references, templates
    and examples are distinct content types.
10. **Portable conventions.** Follow the target platform's documented
    skill format. Avoid unsupported frontmatter fields or
    platform-specific assumptions in universal skill content.

------------------------------------------------------------------------

# Recommended repository structure

Use this as the initial structure. Adjust only when there is a clear
content or maintainability reason.

``` text
trading-research-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── COMPATIBILITY.md
│
├── skills/
│   ├── market-data/
│   ├── technical-analysis/
│   ├── quantitative-analysis/
│   ├── strategy-research/
│   ├── backtesting/
│   ├── statistical-validation/
│   ├── fundamental-analysis/
│   ├── macro-analysis/
│   ├── news-and-sentiment/
│   ├── portfolio-management/
│   ├── risk-management/
│   ├── paper-trading/
│   └── research-reporting/
│
├── strategies/
│   ├── trend-following/
│   ├── momentum/
│   ├── breakout/
│   ├── mean-reversion/
│   ├── volatility/
│   ├── volume-flow/
│   ├── relative-strength/
│   ├── factor-investing/
│   ├── market-neutral/
│   └── event-driven/
│
├── agents/
│   ├── quant-researcher/
│   ├── technical-analyst/
│   ├── fundamental-analyst/
│   ├── macro-analyst/
│   ├── portfolio-manager/
│   ├── risk-manager/
│   ├── backtest-auditor/
│   ├── data-quality-analyst/
│   └── research-critic/
│
├── references/
│   ├── quantitative-methods/
│   ├── trading-strategies/
│   ├── fundamental-analysis/
│   ├── macroeconomics/
│   ├── risk-management/
│   └── research-methodology/
│
├── templates/
│   ├── investment-thesis.md
│   ├── backtest-report.md
│   ├── portfolio-report.md
│   ├── market-analysis.md
│   ├── company-research.md
│   ├── risk-report.md
│   └── trade-journal.md
│
└── examples/
    ├── technical-analysis/
    ├── strategy-research/
    ├── backtesting/
    ├── company-research/
    └── portfolio-analysis/
```

A folder under `skills/` is a genuine reusable skill. A folder under
`strategies/` contains formal strategy definitions. A folder under
`agents/` contains a specialist role and its workflow. Do not count
these different artefacts as interchangeable skills.

------------------------------------------------------------------------

# How to use this prompt sequence

1.  Create an empty Git repository named `trading-research-skills`.
2.  Open it in Claude Code, Codex or another coding assistant.
3.  Submit Prompt 1 and let the agent complete the milestone.
4.  Review the files and any decisions before submitting Prompt 2.
5.  Continue in order. Each prompt must inspect and build on the
    existing repository.
6.  Run the final independent review before publishing.

Do not ask the coding assistant to generate the entire bundle in one
pass. Build, inspect and refine it incrementally.

------------------------------------------------------------------------

# PROMPT 1 --- Establish the project identity, scope and content architecture

Act as a senior AI skills architect, quantitative-finance researcher and
technical documentation lead.

Create the foundation for **Trading Research Skills**, a
provider-independent collection of reusable AI skills for trading and
investment research.

## Product boundaries

This is a pure content bundle. It is not a software application or
developer toolkit.

Do not create: - Installers. - A CLI. - A Python package. - Application
code or services. - A database layer. - A mandatory calculation
engine. - Live brokerage execution.

Do not create `pyproject.toml`, package metadata, CLI entry points,
installer scripts or application launchers.

Optional scripts may later be included as supporting files within an
individual skill, but the skills must remain usable without them.

## Content architecture

Keep these concepts separate:

-   **Skills:** reusable AI instructions and workflows.
-   **Strategies:** explicit, testable trading or investment rule
    definitions.
-   **Agents:** specialist role instructions that coordinate relevant
    skills.
-   **References:** detailed methodology and domain knowledge.
-   **Templates:** reusable report and analysis structures.
-   **Examples:** worked demonstrations with clearly labelled data and
    assumptions.

## Initial tasks

1.  Inspect the repository.
2.  Create the content-first directory structure described in this
    document.
3.  Write a clear README explaining the product and its boundaries.
4.  Write CONTRIBUTING.md with rules for adding and reviewing content.
5.  Write COMPATIBILITY.md, distinguishing confirmed platform
    conventions from unverified assumptions.
6.  Write CHANGELOG.md.
7.  Select and document an appropriate open-source licence, but do not
    assume rights to third-party material.
8.  Define the standard structure for `SKILL.md`.
9.  Define naming, metadata, cross-reference and versioning conventions.
10. Create a content roadmap and a coverage matrix.

## Quality requirements

-   Keep universal skill content independent of any one model vendor.
-   Do not promise identical behavior across all assistants.
-   Do not invent platform capabilities.
-   Do not add empty placeholder files.
-   Keep documentation concise, accurate and useful.
-   Make the repository understandable to a non-programmer.

## Deliverable

Report the files created, architecture decisions, unresolved questions
and the next recommended milestone. Do not start implementing all skills
in this milestone.

------------------------------------------------------------------------

# PROMPT 2 --- Define the skill-writing standard and reusable skill templates

Continue in the existing repository. Inspect the project conventions
before editing.

Create a consistent authoring standard for all Trading Research Skills
content.

## Standard skill structure

Each skill folder must contain a `SKILL.md`. Add supporting references,
examples or optional assets only when useful.

Each `SKILL.md` should include, as appropriate:

-   Skill name and concise description.
-   Intended purpose.
-   When to use and when not to use it.
-   Required inputs.
-   Optional inputs.
-   Data requirements and acceptable alternatives.
-   Step-by-step workflow.
-   Analysis methods and decision criteria.
-   Risk, uncertainty and quality controls.
-   Expected output structure.
-   Limitations and failure conditions.
-   Related skills, strategies, agents and references.

Use only metadata fields supported by the relevant skill convention. Do
not invent frontmatter fields and assume every platform will understand
them.

## Progressive disclosure

Keep the main skill file focused on the task. Put extensive formulas,
taxonomies, examples and domain-specific detail in supporting reference
documents. Link to those documents from the skill.

Do not make every skill load the entire reference library.

## Reusable templates

Create: - A standard skill authoring template. - A strategy definition
template. - A specialist agent template. - A research reference
template. - A worked-example template. - A skill review checklist.

## Quality bar

A skill must do more than tell an assistant to "analyse" a topic. It
must define a useful workflow, required evidence, analytical methods,
checks and deliverables.

Create one fully written example skill to demonstrate the standard.
Review it for clarity, portability and practical usefulness.

------------------------------------------------------------------------

# PROMPT 3 --- Create the market-data and data-quality skills

Build the market-data skill family. These are instructions for an AI
assistant working with data available in its host environment,
user-provided files or permitted sources. They are not a data platform.

Create skills for:

1.  Market data ingestion and inspection.
2.  Data normalization.
3.  Data quality auditing.
4.  Missing-data analysis.
5.  Duplicate and timestamp checks.
6.  Corporate-action and adjusted-price awareness.
7.  Multi-timeframe data analysis.
8.  Market calendar and session awareness.
9.  Data provenance and freshness assessment.

## Supported user-provided formats

Where the host supports file access, explain workflows for CSV,
Excel/XLSX, Parquet, JSON and other common structured formats. Do not
assume every assistant can read every format directly.

## Common market-data fields

Recognize, where available: - Date or timestamp. - Open, high, low and
close. - Adjusted close. - Volume. - Symbol. - Exchange. - Currency. -
Frequency and timezone metadata.

Do not assume all fields are present.

## Required checks

Teach the assistant to identify and report: - Missing observations and
sessions. - Duplicate timestamps. - Invalid OHLC relationships. -
Negative or implausible prices. - Missing or anomalous volume. -
Unexplained discontinuities. - Mixed currencies or units. - Inconsistent
adjusted and unadjusted prices. - Potential survivorship bias. -
Potential look-ahead bias. - Unknown source, timestamp or data
frequency.

Never silently repair or overwrite source data. Describe any proposed
transformation and preserve the distinction between original and
transformed values.

## No-key operation

Every core skill must provide a useful workflow using user-supplied data
alone. External sources may be described as optional, but do not require
a provider account or API key.

Do not imply that the skill bundle supplies real-time or unlimited free
market data.

Create complete skills with relevant references and examples. Avoid
duplicating the same generic data-quality instructions in every file.

------------------------------------------------------------------------

# PROMPT 4 --- Create technical-analysis and quantitative-analysis skills

Build the technical and quantitative analysis skill families.

## Technical-analysis skills

Create workflows for: - Trend analysis. - Price action analysis. -
Support and resistance research. - Market structure. - Moving
averages. - RSI. - MACD. - Bollinger Bands. - ATR. - ADX and directional
movement. - Stochastic oscillator. - ROC and momentum. - VWAP. - OBV and
money-flow indicators. - Donchian and Keltner channels. - Volume and
relative-volume analysis. - Multi-timeframe analysis. - Volatility
analysis.

For every indicator or method, explain: - What it measures. - Inputs and
assumptions. - Formula or calculation concept. - Interpretation. -
Common failure modes. - Sensitivity to timeframe and market regime. -
How to avoid look-ahead and misleading chart interpretation.

Do not treat an indicator as a standalone buy or sell recommendation.

## Quantitative-analysis skills

Create workflows for: - Simple and logarithmic returns. - Cumulative and
annualized returns. - Rolling statistics. - Volatility and realized
volatility. - Correlation and covariance. - Beta and alpha estimation. -
Drawdown. - Sharpe, Sortino and Calmar ratios. - Information ratio and
tracking error. - Value at Risk and Conditional Value at Risk. -
Portfolio volatility and risk contribution. - Statistical distribution
and outlier analysis.

Explain assumptions about sampling frequency, annualization, benchmark
selection, risk-free rates and missing observations.

## Calculation discipline

When the host can execute code or use spreadsheet functions, the skill
may direct it to use those facilities for deterministic calculations.
When it cannot, the skill must state the limitation and use transparent
calculations only where feasible.

Never invent a calculation result. Show formulas, units, inputs and
assumptions where practical.

Create complete `SKILL.md` files, supporting references and worked
examples.

------------------------------------------------------------------------

# PROMPT 5 --- Create strategy research and strategy definition content

Build a strategy research library. Strategy definitions must be explicit
and testable, not vague descriptions of trading styles.

## Strategy families

Create strategy definitions and associated research workflows for:

1.  Trend following.
2.  Moving-average crossover.
3.  Momentum.
4.  Relative strength.
5.  Breakout.
6.  Mean reversion.
7.  Bollinger Band strategies.
8.  RSI-based strategies.
9.  MACD-based strategies.
10. Volatility strategies.
11. ATR-based strategies.
12. Volume and money-flow strategies.
13. VWAP strategies.
14. Pairs trading.
15. Statistical-arbitrage research.
16. Market-neutral strategies.
17. Sector rotation.
18. Factor investing.
19. Multi-timeframe strategies.
20. Event-driven research.

## Required strategy specification

Each strategy must document:

-   Unique name and identifier.
-   Strategy family.
-   Market hypothesis.
-   Intended asset classes and timeframes.
-   Required data.
-   Entry conditions.
-   Exit conditions.
-   Position-sizing concept.
-   Risk controls.
-   Parameters and parameter ranges.
-   Execution assumptions.
-   Expected market regimes.
-   Known weaknesses and failure conditions.
-   Appropriate benchmarks.
-   Validation requirements.
-   Example configuration or worked example.

Separate signal generation, position sizing, portfolio constraints and
execution assumptions.

## Research skills

Create skills for: - Strategy ideation. - Hypothesis formulation. - Rule
specification. - Strategy comparison. - Parameter research. - Regime
analysis. - Robustness assessment. - Strategy rejection. - Strategy
documentation.

Do not label conceptual strategies as implemented or validated. Do not
imply that inclusion in the catalogue demonstrates profitability.

------------------------------------------------------------------------

# PROMPT 6 --- Create backtesting and historical evaluation skills

Create a rigorous backtesting skill family. The bundle provides research
instructions and methodology; it does not need to include a mandatory
backtesting application or engine.

Create skills for:

1.  Backtest design.
2.  Vectorized backtest methodology.
3.  Event-driven backtest methodology.
4.  Execution assumptions.
5.  Transaction-cost modelling.
6.  Slippage and spread modelling.
7.  Position and cash accounting review.
8.  Benchmark selection.
9.  Walk-forward testing.
10. Out-of-sample validation.
11. Parameter sensitivity analysis.
12. Backtest reporting.

## Required methodology

Explain how to evaluate: - Historical OHLCV data. - Signal timing. -
Order timing. - Initial capital. - Position sizing. - Fees. -
Slippage. - Spread. - Liquidity assumptions. - Stop-loss and take-profit
rules. - Cash and exposure constraints. - Rebalancing. -
Benchmark-relative performance.

## Bias controls

Explicitly address: - Look-ahead bias. - Survivorship bias. - Data
snooping. - Selection bias. - Corporate actions. - Missing data. -
Trading calendars. - Execution timing. - Transaction costs. - Delisted
securities. - Parameter overfitting.

A signal based on a completed bar must not be assumed executable earlier
within that same bar unless the stated execution model justifies it.

## Performance reporting

Define and interpret: - Total return. - CAGR, where appropriate. -
Annualized volatility. - Maximum drawdown. - Sharpe and Sortino
ratios. - Calmar ratio. - Win rate. - Profit factor. - Average win and
loss. - Expectancy. - Exposure. - Turnover. - Trade count. -
Benchmark-relative performance.

Explain why small samples, unrealistic fills and weak data can
invalidate apparently attractive results.

Every backtest report must distinguish historical simulation from live
performance and future expectations.

------------------------------------------------------------------------

# PROMPT 7 --- Create statistical validation and independent audit skills

Build a skeptical, evidence-led validation family.

Create skills for: - In-sample and out-of-sample separation. -
Walk-forward analysis. - Rolling-window validation. - Expanding-window
validation. - Parameter sensitivity. - Monte Carlo trade-sequence
analysis. - Bootstrap confidence intervals. - Permutation testing where
appropriate. - Multiple-testing warnings. - Probability of backtest
overfitting, where the method and assumptions are defensible. - Deflated
Sharpe Ratio, where inputs and assumptions are available. -
Regime-specific performance. - Benchmark and factor exposure analysis. -
Independent backtest audit.

## Audit checklist

The backtest-auditor skill must inspect: - Data provenance and
quality. - Sample size. - Signal timing. - Execution assumptions. - Fees
and slippage. - Survivorship and look-ahead bias. - Parameter
selection. - Out-of-sample integrity. - Benchmark choice. - Statistical
uncertainty. - Reproducibility.

## Research disposition

Use evidence-based conclusions such as: - Insufficient evidence. -
Exploratory result. - Promising but unvalidated. - Provisionally robust
under stated assumptions. - Rejected or not robust.

Do not compress all dimensions into an unexplained magic score. If a
quality score is used, show its dimensions, evidence and limitations.

Do not claim a statistical method has been performed when the necessary
data or calculations are unavailable. Clearly distinguish a suggested
test from a completed test.

------------------------------------------------------------------------

# PROMPT 8 --- Create fundamental, company and valuation research skills

Build a comprehensive fundamental-research family.

Create skills for: 1. Company overview. 2. Business model analysis. 3.
Revenue and earnings analysis. 4. Income-statement analysis. 5.
Balance-sheet analysis. 6. Cash-flow analysis. 7. Profitability and
efficiency ratios. 8. Leverage and liquidity analysis. 9. Valuation
multiples. 10. Discounted cash-flow modelling. 11. Comparable-company
analysis. 12. Earnings quality. 13. Capital allocation. 14. Management
and governance research. 15. Competitive positioning. 16. Investment
thesis development.

## Research standards

Distinguish: - Reported facts. - Source-reported financial figures. -
Calculated metrics. - Analyst assumptions. - Forecasts. -
Interpretations. - Unknown or unavailable information.

When source access is available, prefer primary materials such as
company filings, audited reports, official investor-relations material
and regulatory disclosures.

Record reporting period, publication date, currency, units and source
where available. Do not mix fiscal periods or currencies without
disclosure.

For valuation work, disclose assumptions, terminal value sensitivity,
discount-rate assumptions, share-count treatment, debt and cash
treatment, and scenario limitations.

Do not invent financial statements, filings, management quotations or
valuation inputs. If the necessary evidence is unavailable, state what
is missing.

Create complete skills, references and report templates.

------------------------------------------------------------------------

# PROMPT 9 --- Create macroeconomic, cross-asset, news and event research skills

Build macroeconomic and market-context research workflows.

## Macroeconomic skills

Create skills for: - Inflation analysis. - Interest-rate analysis. -
Employment and labour-market analysis. - Economic growth. - Central-bank
policy. - Yield curves. - Currency markets. - Commodities. - Credit
conditions. - Financial liquidity. - Business-cycle analysis. -
Cross-asset relationships. - Market regime analysis.

Where historical macro data is used, explain release dates, revisions
and data vintages. Avoid using revised values as if they were known to
investors at the historical decision date.

## News and event skills

Create skills for: - News research. - Source verification. - Sentiment
analysis. - Earnings-event research. - Corporate-event analysis. -
Event-impact scenario analysis.

## Evidence standards

-   Distinguish a news report from a confirmed primary-source
    disclosure.
-   Record publication time and relevant event time when available.
-   Do not present stale information as breaking news.
-   Separate factual event descriptions from interpretation.
-   Avoid unsupported causal claims.
-   Identify conflicting reports.
-   Do not fabricate headlines, quotations or citations.

Include source-quality assessment and uncertainty in outputs.

------------------------------------------------------------------------

# PROMPT 10 --- Create portfolio management and risk management skills

Build practical portfolio and risk research workflows.

## Portfolio skills

Create skills for: - Portfolio construction. - Asset allocation. -
Position sizing. - Risk budgeting. - Correlation analysis. -
Concentration analysis. - Rebalancing. - Benchmark comparison. - Factor
exposure. - Scenario analysis. - Portfolio stress testing. - Drawdown
analysis. - Performance attribution.

## Risk-management skills

Create skills for: - Position risk. - Maximum position size. - Sector
and asset exposure. - Volatility targeting. - Stop-loss sizing. - Gap
risk. - Liquidity risk. - Concentration risk. - Correlation risk. -
Leverage risk. - Counterparty risk. - Model risk. - Portfolio-level risk
limits.

All limits and assumptions must be explicit and configurable. Do not
assume one risk policy suits all users.

## Required output discipline

Distinguish measured exposure from estimated exposure. Identify missing
holdings, stale prices, unknown correlations and incomplete portfolio
data.

Explain that historical volatility and correlation can change,
especially during market stress.

Do not make personalized investment recommendations from incomplete
information. Present analytical alternatives, assumptions and trade-offs
clearly.

------------------------------------------------------------------------

# PROMPT 11 --- Create specialist agent profiles and research orchestration instructions

Create specialist AI role profiles. These are reusable instructions for
the host assistant, not separate LLM services or autonomous software
agents.

Create these roles:

1.  Quantitative Researcher.
2.  Technical Analyst.
3.  Fundamental Analyst.
4.  Macro Analyst.
5.  Portfolio Manager.
6.  Risk Manager.
7.  Backtest Auditor.
8.  Data Quality Analyst.
9.  Strategy Researcher.
10. Market Regime Analyst.
11. News and Event Researcher.
12. Investment Thesis Reviewer.
13. Research Critic.
14. Research Report Writer.

## Agent profile requirements

Each role must define: - Mission. - Responsibilities. - Relevant
skills. - Required inputs. - Workflow. - Evidence standards. - Expected
output. - Limitations. - Escalation conditions. - Questions it should
ask when essential information is missing.

## Orchestration instructions

Create a Trading Research Coordinator skill that helps the host
assistant:

1.  Understand the user's research task.
2.  Identify the relevant domain.
3.  Select only the necessary skills and specialist roles.
4.  Check whether required data is available.
5.  Identify missing inputs and assumptions.
6.  Use deterministic calculations or host-supported tools where
    available.
7.  Request independent review when warranted.
8.  Reconcile conflicting findings.
9.  Preserve evidence provenance.
10. Produce a concise, structured deliverable.

Create a separate Investment Research Coordinator workflow for
fundamental, macroeconomic and portfolio research.

Do not imply that multiple independent models or background agents are
running unless the host platform actually supports that capability. The
instructions must work as a single-assistant workflow.

------------------------------------------------------------------------

# PROMPT 12 --- Create paper-trading, reporting and knowledge-management skills

Build the remaining operational research workflows without implementing
live brokerage execution.

## Paper-trading skills

Create workflows for: - Paper-trade planning. - Hypothetical order
documentation. - Trade journaling. - Entry and exit rationale. -
Risk/reward scenario analysis. - Position monitoring from user-supplied
updates. - Trade review. - Rule-compliance review. - Performance
attribution. - Lessons-learned documentation.

Do not claim an order was submitted or executed. Clearly distinguish
hypothetical paper trades from actual broker activity.

## Reporting skills

Create workflows and templates for: - Market analysis. - Technical
analysis. - Strategy research. - Backtest results. - Statistical
validation. - Fundamental company research. - Macro outlook. - Portfolio
analysis. - Risk assessment. - Investment thesis. - Trade journal. -
Research audit.

Every report should include, where relevant: - Date and scope. - Data
sources and provenance. - Data period and freshness. - Methodology. -
Assumptions. - Results. - Limitations. - Risks. - Missing information. -
Citations or source references.

## Knowledge management

Create workflows for: - Maintaining a research journal. - Tracking
hypotheses. - Recording strategy versions. - Comparing prior forecasts
with outcomes. - Maintaining an evidence ledger. - Documenting rejected
ideas. - Reviewing research decisions.

Do not create a database or application. Use user-accessible documents
and files supported by the host assistant.

------------------------------------------------------------------------

# PROMPT 13 --- Complete and review the full skills catalogue

Inspect the repository and create a coverage matrix for the following 60
core skill areas. Reuse existing work; do not create duplicates.

## A. Market data and data quality

1.  Market data ingestion and inspection.
2.  Data normalization.
3.  Data quality auditing.
4.  Missing-data analysis.
5.  Corporate-action awareness.
6.  Multi-timeframe data analysis.
7.  Market calendar awareness.
8.  Data provenance and freshness.

## B. Technical and quantitative analysis

9.  Technical indicator analysis.
10. Price action analysis.
11. Trend analysis.
12. Momentum analysis.
13. Volatility analysis.
14. Volume analysis.
15. Support and resistance research.
16. Market structure analysis.
17. Statistical market analysis.

## C. Strategy research and signals

18. Strategy hypothesis development.
19. Trend-following research.
20. Momentum strategy research.
21. Breakout strategy research.
22. Mean-reversion research.
23. Relative-strength research.
24. Volume-flow strategy research.
25. Multi-factor strategy research.
26. Trading signal evaluation.

## D. Backtesting and validation

27. Backtest design.
28. Vectorized backtest methodology.
29. Event-driven backtest methodology.
30. Transaction-cost modelling.
31. Walk-forward testing.
32. Out-of-sample validation.
33. Parameter sensitivity analysis.
34. Monte Carlo robustness analysis.
35. Backtest auditing.

## E. Fundamental and company research

36. Company research.
37. Financial statement analysis.
38. Valuation analysis.
39. Earnings analysis.
40. Business quality assessment.
41. Competitive positioning.
42. Investment thesis development.

## F. Macro and cross-asset research

43. Macroeconomic analysis.
44. Central-bank policy analysis.
45. Interest-rate and yield-curve analysis.
46. Currency and commodity analysis.
47. Cross-asset analysis.
48. Market regime analysis.

## G. News, events and sentiment

49. News research.
50. Sentiment analysis.
51. Earnings-event research.
52. Corporate-event analysis.

## H. Portfolio and risk

53. Portfolio construction.
54. Position sizing.
55. Portfolio optimization.
56. Risk budgeting.
57. Portfolio stress testing.
58. Drawdown analysis.
59. Exposure and concentration analysis.
60. Portfolio performance attribution.

## Completion rules

For each skill: - Confirm that a real `SKILL.md` exists. - Check that it
has a specific use case and workflow. - Check required and optional
inputs. - Check evidence and data-quality requirements. - Check
limitations and risk controls. - Check references and examples. - Check
for duplication or contradiction. - Mark implementation status honestly.

Report: - Complete. - Partial. - Missing. - Needs revision. - Reviewed
for portability.

Do not inflate the catalogue with trivial variations or empty skill
files. Quality and distinct utility matter more than reaching a
numerical target.

------------------------------------------------------------------------

# PROMPT 14 --- Portability and compatibility review

Act as an independent AI skills portability specialist.

Review the complete bundle for use with Claude, Codex and other
compatible AI assistants.

## Review criteria

1.  Check each skill's format against documented conventions for its
    intended platform.
2.  Separate universal content from platform-specific metadata or
    instructions.
3.  Avoid requiring a particular model, vendor, API or subscription.
4.  Identify references to tools or capabilities that may not exist in
    every host.
5.  Provide alternatives when file access, browsing, code execution or
    multi-agent features are unavailable.
6.  Keep skills self-contained enough to be useful when loaded
    individually.
7.  Ensure cross-references use stable repository-relative paths.
8.  Remove assumptions that every assistant can execute Python, access
    the internet or inspect local files.
9.  Ensure no skill claims it can access data or perform actions
    unavailable to the host.
10. Document known differences without claiming untested compatibility.

Do not create installers, adapters that perform software installation,
CLI commands or packages. This is a content portability review only.

Update COMPATIBILITY.md with: - Platform. - Skill convention used. -
Documented support. - Features required. - Known limitations. -
Verification status. - Date reviewed.

Do not mark a platform as tested unless it has actually been tested.

------------------------------------------------------------------------

# PROMPT 15 --- Final content, research and safety audit

Act as an independent principal reviewer. Assume the previous authors
may have made mistakes.

Inspect the actual files, not just the README.

## 1. Content quality

Check: - Every skill has a meaningful workflow. - Skills are not
superficial prompt fragments. - Skills have appropriate inputs and
outputs. - Supporting references are useful and correctly linked. -
Templates are practical. - Examples are complete and labelled. - Skills
do not duplicate or contradict one another. - Specialist roles invoke
relevant skills rather than restating the entire library.

## 2. Quantitative correctness

Review formulas and methodologies for: - Returns. - Annualization. -
Volatility. - Correlation. - Beta. - Drawdown. - Risk metrics. -
Position sizing. - Portfolio calculations. - Indicator interpretation. -
Backtest timing. - Transaction costs. - Statistical validation.

Flag unsupported or oversimplified claims. Do not claim a calculation
has been independently tested if it has only been described.

## 3. Evidence and research integrity

Check: - Source quality. - Primary-source preference. - Citation
integrity. - Date and timestamp handling. - Data provenance. - Stale
information disclosure. - Fact versus interpretation separation. -
Treatment of conflicting evidence. - Treatment of missing data.

Identify any invented citations, unsupported facts or unjustified
certainty.

## 4. Financial safety

Verify: - No guaranteed-profit claims. - No unsupported performance
claims. - No implication that backtests prove future returns. - No
autonomous live-trading instructions presented as an implemented
capability. - Paper trading is clearly labelled hypothetical. - Risk and
uncertainty are visible. - Incomplete data is not concealed. -
User-specific advice is not presented as certain from inadequate inputs.

## 5. Product-boundary audit

Search the repository for unwanted software infrastructure. Remove
any: - Installer. - CLI. - Python package. - Application or server. -
Database system. - Mandatory API-key dependency. - Live execution
system.

Optional scripts inside a particular skill may remain only when they are
clearly supporting assets and the skill has a non-script fallback.

## 6. Final deliverables

Update: - README.md. - COMPATIBILITY.md. - CONTRIBUTING.md. -
CHANGELOG.md. - Skill catalogue. - Coverage matrix. - Known
limitations. - Release notes.

## Final verdict

Classify the bundle as: - Ready for public release. - Ready with
documented limitations. - Not ready for release.

Provide a prioritized list of defects with file paths, evidence, impact
and proposed corrections.

Do not hide deficiencies to make the bundle appear finished.

------------------------------------------------------------------------

# Suggested release checklist

Before publishing, verify:

-   [ ] The repository is named `trading-research-skills`.
-   [ ] The README accurately describes a pure AI skills bundle.
-   [ ] No installer, CLI, package or application has been added.
-   [ ] Each genuine skill has a `SKILL.md`.
-   [ ] Strategy definitions are separate from skills.
-   [ ] Specialist agent profiles are separate from skills.
-   [ ] References and templates are linked correctly.
-   [ ] Examples distinguish synthetic from real data.
-   [ ] No mandatory API key is required for core workflows.
-   [ ] No separate LLM API key is required.
-   [ ] Skills explain what to do when browsing or code execution is
    unavailable.
-   [ ] Data provenance and freshness are addressed.
-   [ ] Backtesting limitations and statistical uncertainty are
    explicit.
-   [ ] No profitability guarantees or unsupported claims exist.
-   [ ] Platform compatibility claims are evidence-based.
-   [ ] An independent content and safety review has been completed.

------------------------------------------------------------------------

# Final product positioning

**Trading Research Skills**\
*Universal AI skills for quantitative trading and investment research.*

A modular collection of AI skills, specialist research workflows,
strategy definitions and knowledge resources for market analysis,
quantitative research, backtesting, fundamental analysis, portfolio
management and risk assessment.

Designed for Claude, Codex and other compatible AI assistants.

No mandatory API keys. No separate LLM API integration. No proprietary
trading platform. No autonomous live trading.

**Core principle:** users bring their AI assistant and available data;
Trading Research Skills provides the structured research methods,
analytical workflows and reusable expertise.
