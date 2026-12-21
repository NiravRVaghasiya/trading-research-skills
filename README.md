<div align="center">

# 📈 Trading Research Skills

**Universal AI skills for quantitative trading and investment research.**

*You bring your AI assistant and your data. The bundle brings the research methods.*

[![Version](https://img.shields.io/badge/version-0.16.0-blue)](CHANGELOG.md)
[![Status](https://img.shields.io/badge/status-ready%20with%20documented%20limitations-yellow)](ROADMAP.md#final-audit-milestone-15)
[![Skills](https://img.shields.io/badge/skills-115-brightgreen)](skills/README.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![Format](https://img.shields.io/badge/format-Agent%20Skills-8A2BE2)](COMPATIBILITY.md)

[Quick start](#-quick-start) •
[Install](#-install-for-your-assistant) •
[Use](#-using-the-skills) •
[Find a skill](#-which-skill-do-i-need) •
[What's inside](#-whats-inside) •
[Status](#-status-and-limitations)

</div>

---

Trading Research Skills is a collection of plain-Markdown **skills**: written
instructions you add to an AI assistant. Each one teaches the assistant a careful,
repeatable way to do one research task, such as checking a price file for errors,
auditing a backtest or valuing a company from its cash flows.

| ✅ This bundle **is** | ❌ This bundle **is not** |
|---|---|
| Plain-text Markdown instructions for AI assistants | An app, website, server or desktop program |
| Research workflows, checklists and report templates | An installer, command-line tool or Python package |
| Strategy definitions written as testable rules | A trading platform or broker connection |
| Usable with files and information you supply | A data feed: it supplies no prices or news |
| Provider-independent | Tied to one AI company or a separate paid API key |

> [!IMPORTANT]
> It never places trades. Paper-trading skills record **hypothetical** trades only,
> and every paper output is headed *PAPER - hypothetical, no order sent*.

## 📊 At a glance

| 115 | 60 | 14 | 20 | 12 | 15 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **skills** | **research areas** | **specialist roles** | **strategy definitions** | **report templates** | **worked examples** |

## 🚀 Quick start

**1. Get the files**

```bash
git clone https://github.com/NiravRVaghasiya/trading-research-skills.git
```

Or download the ZIP from the green **Code** button on GitHub and unzip it.

**2. Copy the skills you want into your assistant's skills folder.** Skills are
grouped in category folders (`skills/<category>/<skill-name>/`). Copy the inner
`<skill-name>` folder, not the category folder. See
[Install for your assistant](#-install-for-your-assistant) for the exact place.

**3. Ask in plain words.** For example:

> *"Here is my daily price file for XYZ. Check it for data problems before I
> backtest with it."*

The assistant picks the matching skill (`data-quality-audit` here), follows its
steps, and labels every figure it reports.

> [!TIP]
> Not sure where to start? Install `trading-research-coordinator` or
> `investment-research-coordinator` alongside the skills you need. They plan a
> multi-step request and say which skill to use for each step.

## 🧩 Install for your assistant

Each skill is one folder that holds a `SKILL.md` file and, sometimes, a
`references/` folder. Copy the whole folder. Paths below come from each vendor's
documentation; **none has been tested yet**
([COMPATIBILITY.md](COMPATIBILITY.md) has the details).

<details>
<summary><b>Claude Code</b></summary>

<br>

| Scope | Folder |
|---|---|
| All your projects | `~/.claude/skills/<skill-name>/` |
| One project | `.claude/skills/<skill-name>/` in that project |

Copy **one** skill (from the cloned repository folder):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skills\market-data\data-quality-audit "$HOME\.claude\skills\"
```

```bash
mkdir -p ~/.claude/skills
cp -r skills/market-data/data-quality-audit ~/.claude/skills/
```

Copy **every** skill, flattened out of the category folders:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Get-ChildItem skills -Directory | Get-ChildItem -Directory | Copy-Item -Destination "$HOME\.claude\skills" -Recurse -Force
```

```bash
mkdir -p ~/.claude/skills
cp -r skills/*/*/ ~/.claude/skills/
```

Run `/skills` in Claude Code to confirm they loaded.

</details>

<details>
<summary><b>Claude apps (web, desktop, mobile)</b></summary>

<br>

1. Zip **one skill folder** (for example `data-quality-audit/`, with its
   `SKILL.md` inside).
2. Upload the ZIP in the **Skills** section of Settings.
3. Code execution must be turned on for skills to be available (an account or
   organisation setting). These skills do not need to run code themselves.

</details>

<details>
<summary><b>OpenAI Codex (CLI and IDE extension)</b></summary>

<br>

| Scope | Folder |
|---|---|
| One repository | `.agents/skills/<skill-name>/` |
| All your work | `~/.agents/skills/<skill-name>/` |

```bash
mkdir -p ~/.agents/skills
cp -r skills/market-data/data-quality-audit ~/.agents/skills/
```

Newer Codex versions may not show skill descriptions to the model by default.
If a skill is not picked up, ask for it by name: *"Use the data-quality-audit
skill on this file."*

</details>

<details>
<summary><b>Any other assistant</b></summary>

<br>

Paste the contents of a skill's `SKILL.md` into the conversation as
instructions. When a step names a file in `references/`, paste that file too.
Results vary between assistants.

</details>

> [!NOTE]
> Install only the categories you use. Every installed skill adds a line to the
> assistant's skill list, and some assistants cap the length of that list.

## 💬 Using the skills

**Ask for the task, not the skill.** The assistant matches your request to a
skill's description. A few example requests:

| You ask | Skill that answers |
|---|---|
| *"Is this CSV of prices clean enough to backtest?"* | `data-quality-audit` |
| *"What's the Sharpe ratio and max drawdown of these monthly returns?"* | `risk-adjusted-performance` |
| *"Turn 'buy pullbacks in an uptrend' into exact rules I can test."* | `strategy-rule-specification` |
| *"Check my backtest for look-ahead bias and cost mistakes."* | `backtest-audit` |
| *"I tried 40 parameter sets. Is the best one real or luck?"* | `multiple-testing-adjustment` |
| *"Value this company from these three years of statements."* | `dcf-valuation`, `valuation-multiples` |
| *"How big is the market for restaurant software, and is this company's growth forecast realistic?"* | `market-sizing` |
| *"How much of my portfolio's risk comes from each fund?"* | `portfolio-risk-decomposition` |
| *"Plan a paper trade for this breakout, with a stop and target."* | `paper-trade-planning` |

**What to expect in every answer**

- 🏷️ **Labelled figures.** Each number is marked *User-provided*, *Retrieved*,
  *Derived*, *Estimated*, *Stale*, *Synthetic* or *Unavailable*.
- 🛑 **Questions before guesses.** Each skill says when to stop and ask, for
  example when prices may be unadjusted or the data are too short.
- 📉 **Uncertainty shown.** Ratios come with sample sizes, and backtests are
  described as historical simulations, not forecasts.
- 🧰 **Works with what your assistant can do.** With no file access you paste
  the data; with no code you get spreadsheet formulas or a hand calculation;
  with no browsing the skill works only from what you supply.

<details>
<summary><b>Using roles, strategies and templates</b></summary>

<br>

| Content | How to use it |
|---|---|
| **Roles** (`agents/<role>/ROLE.md`) | Paste the role file as instructions, with the skills it names installed, e.g. *"Act as the Backtest Auditor and review this report."* |
| **Strategies** (`strategies/<family>/<name>.md`) | Attach or paste one and ask the assistant to research it: *"Test the rules in this strategy file on my data."* Every strategy is *Defined*, not proven. |
| **Templates** (`templates/<report>.md`) | Ask for a report in that structure: *"Write the results up using the backtest-report template."* |
| **Examples** (`examples/`) | Read them to see a full workflow on labelled synthetic data. |

</details>

## 🔎 Which skill do I need?

| I want to… | Start with |
|---|---|
| Check or prepare price data | `market-data-inspection`, `data-quality-audit` |
| Read a chart or an indicator | `technical-indicator-analysis`, `trend-analysis` |
| Measure return, risk or correlation | `return-calculation`, `risk-adjusted-performance`, `correlation-beta-analysis` |
| Turn an idea into a testable strategy | `strategy-hypothesis`, `strategy-rule-specification` |
| Build or review a backtest | `backtest-design`, `backtest-audit` |
| Know whether a result is luck | `out-of-sample-validation`, `multiple-testing-adjustment` |
| Research a company | `company-overview`, `financial-statement-analysis` |
| Size a market or check a growth claim | `market-sizing` |
| Read the economy or rates | `macro-indicator-analysis`, `rates-yield-curve` |
| Check a news story or event | `source-verification`, `news-research` |
| Build, size or stress a portfolio | `portfolio-construction`, `position-sizing`, `portfolio-stress-testing` |
| Plan and review paper trades | `paper-trade-planning`, `trade-review` |
| Write the result up | `research-report-writing` |
| Do several of these in one request | `trading-research-coordinator`, `investment-research-coordinator` |

## 📦 What's inside

<details>
<summary><b>All 15 skill categories (115 skills)</b></summary>

<br>

| Category | Skills | Covers |
|---|:---:|---|
| [`market-data`](skills/market-data) | 9 | Loading, checking and preparing price data |
| [`technical-analysis`](skills/technical-analysis) | 9 | Indicators, trend, momentum, volume, structure |
| [`quantitative-analysis`](skills/quantitative-analysis) | 7 | Returns, volatility, correlation, ratios, tail and portfolio risk |
| [`strategy-research`](skills/strategy-research) | 11 | Ideas to testable rules, comparison and rejection |
| [`backtesting`](skills/backtesting) | 9 | Design, costs, execution and reporting of historical tests |
| [`statistical-validation`](skills/statistical-validation) | 10 | Out-of-sample, walk-forward, bootstrap, overfitting tests |
| [`fundamental-analysis`](skills/fundamental-analysis) | 14 | Statements, quality, valuation, market size and investment thesis |
| [`macro-analysis`](skills/macro-analysis) | 8 | Economy, central banks, rates, FX, commodities, regimes |
| [`news-and-sentiment`](skills/news-and-sentiment) | 6 | News, source checking, events and sentiment |
| [`portfolio-management`](skills/portfolio-management) | 7 | Construction, optimisation, rebalancing, attribution |
| [`risk-management`](skills/risk-management) | 10 | Sizing, exposure, limits, liquidity, leverage, model risk |
| [`paper-trading`](skills/paper-trading) | 6 | Hypothetical trade plans, monitoring, journals, reviews |
| [`research-reporting`](skills/research-reporting) | 2 | Structured reports and research audits |
| [`knowledge-management`](skills/knowledge-management) | 5 | Journal, hypotheses, evidence, forecasts, decisions |
| [`research-coordination`](skills/research-coordination) | 2 | Planning multi-step research across skills and roles |

</details>

| Folder | Contains | Read more |
|---|---|---|
| 🧠 `skills/` | Reusable task workflows, one `SKILL.md` per skill | [skills/README.md](skills/README.md) |
| 📐 `strategies/` | 20 testable strategy definitions in 10 families | [strategies/README.md](strategies/README.md) |
| 👤 `agents/` | 14 specialist roles (e.g. Risk Manager) that use the skills | [agents/README.md](agents/README.md) |
| 📝 `templates/` | 12 report outlines to fill in | [templates/README.md](templates/README.md) |
| 🧪 `examples/` | 15 worked demonstrations on labelled synthetic data | [examples/README.md](examples/README.md) |
| 📚 `references/` | Where shared reference material goes (each skill keeps its own) | [references/README.md](references/README.md) |

A strategy or a role is not a skill; they are counted separately.

## 🧭 Principles

1. **No mandatory API keys.** Core skills work with information and files you provide.
2. **No separate AI key.** You use the assistant you already have.
3. **Provider independence.** No skill assumes one AI vendor or model.
4. **Data honesty.** Skills never invent prices, financials, news, citations or dates.
5. **Labelled data.** Every figure is marked as user-provided, retrieved, estimated, derived, stale, synthetic or unavailable.
6. **Research first.** Analysis, strategy design, historical testing and paper trading. No autonomous live trading.
7. **No performance promises.** A backtest describes the past under assumptions. It does not predict returns.
8. **Small focused skills.** Details live in reference files that load only when needed.

## 🚦 Status and limitations

**Version 0.16.0: ready with documented limitations.** The final content,
research and safety audit (v0.15.0) found no safety problems or formula errors,
and fixed eight minor defects. Version 0.16.0 adds `market-sizing`, which was
added after that audit and has been self-checked only. Before you rely on the
bundle, know that:

- ⚠️ The audit was an AI review pass, **not an independent human review**.
  Everything stays below version 1.0.0 until a person reviews it.
- ⚠️ **No AI platform has been tested.** Install paths come from vendor documentation.
- ⚠️ **No strategy has been tested** on real data. All 20 are *Defined* only.

The full audit, defect list and open limitations are in
[ROADMAP.md](ROADMAP.md#final-audit-milestone-15).

## ⚖️ Important notice

> [!CAUTION]
> This bundle is educational and research material. It is not financial,
> investment, tax or legal advice, and its authors are not acting as your
> adviser. Trading and investing can lose money. AI assistants make mistakes:
> check every calculation and source before relying on it.

## 🤝 Project files

| File | What it covers |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to add and review content; naming and versioning rules |
| [authoring/](authoring/README.md) | Templates and the review checklist for contributors |
| [COMPATIBILITY.md](COMPATIBILITY.md) | What each assistant documents, and what is not verified |
| [ROADMAP.md](ROADMAP.md) | Build milestones, coverage matrix and final audit |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| [LICENSE](LICENSE) | MIT |

<div align="center">

<sub>Built as a pure AI skills bundle: no installer, no CLI, no package, no live trading.</sub>

</div>
