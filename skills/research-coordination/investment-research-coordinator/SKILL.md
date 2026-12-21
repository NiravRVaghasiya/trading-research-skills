---
name: investment-research-coordinator
description: Plans and runs fundamental, macroeconomic, news and portfolio research as one assistant - restates the question, identifies whether it concerns a company, the economy and markets, events, or a portfolio and its risks, selects only the needed skills and specialist roles, checks sources, dates and capabilities, lists missing inputs, keeps facts, assumptions, forecasts and interpretations apart, adds a thesis or critic review when warranted, reconciles conflicting evidence and delivers one structured research result without personal advice. Use when a request spans several steps, such as "research this company", "how does the macro backdrop affect my portfolio?", "review my portfolio's risk", "what does this news mean for my holdings?" or "build an investment thesis". Not for a task one skill covers (use it directly), trading strategy and backtest research (trading-research-coordinator) or personal financial advice.
license: MIT
metadata:
  version: "0.2.1"
---

# Investment Research Coordinator

Produces a **research plan** and a **coordinated research result** for
company, macro, event and portfolio questions: the question restated, the
skills and roles chosen, the sources and their dates, the findings with
evidence types, a review pass where warranted, reconciled conflicts and a
structured conclusion with its uncertainty. Investment questions mix facts,
forecasts and opinions; the coordinator keeps them visibly apart.

**Never broken:** a single assistant performs every role in turn; never
describe roles as separate agents or services unless the host actually runs
them. Never present research as personal advice, and never invent filings,
figures, quotations, news or market data to fill a gap.

## When to use

- Company research from overview to thesis.
- Linking macro or news to companies or portfolios.
- Portfolio reviews combining exposure, risk, stress and attribution.
- When the right skill is unclear.

## When not to use

- One skill covers the task → use it directly.
- Trading rules, signals, backtests → `trading-research-coordinator`.
- "What should I buy?" as personal advice → explain the limits; offer
  research alternatives and assumptions.

## Inputs

### Required

| Input | If missing |
|---|---|
| The question | Ask |
| The purpose and any holdings or entities involved | Ask once; else assume general research and say so |

### Optional

| Input | What it improves |
|---|---|
| Filings, statements, data releases, news items, holdings files | Analysis instead of a plan only |
| Objectives, constraints, limits (for portfolios) | Relevant alternatives |
| Earlier research or thesis | Review rather than restart |

### Data requirements and alternatives

- **Capabilities vary.** Record which exist: file access, code execution,
  spreadsheet functions, browsing. Plan around them.
- **No browsing:** user-supplied documents and data only; recent events and
  prices are *Unavailable* unless supplied. Never fill them from memory.
- **No code execution:** hand calculation for small tables; otherwise give
  formulas and say calculations were not performed.
- **A named skill is not installed:** follow the purpose given for it in
  `references/routing-table.md` and say the specialised skill was not used.

## Workflow

1. **Understand the question:** entity or portfolio, horizon, purpose,
   reader.
2. **Identify the domain(s)** with `references/routing-table.md`: company,
   macro, events, portfolio and risk.
3. **Select the minimum set** of skills and roles; record what was left out.
4. **Check sources and capabilities:** documents and data with dates,
   periods, currencies and vintages; host capabilities.
5. **List missing inputs and assumptions;** ask only for what changes the
   result.
6. **Run the steps** in order, keeping a step log. Use code or spreadsheets
   for calculations where available.
7. **Review pass when warranted** (Methods): `investment-thesis-reviewer`
   for theses, `research-critic` for other work, as a fresh critical reading
   by the same assistant, recorded as such.
8. **Reconcile conflicts:** show both sides, explain why they differ (date,
   source, definition, assumption), weigh them by source quality and
   recency.
9. **Preserve provenance and evidence types** through to the output.
10. **Deliver** the structured result.

**Stop and ask the user when:** the entity is ambiguous, essential
documents are missing, or the user asks for personal advice.

## Methods and decision criteria

| Decision | Rule (default) |
|---|---|
| Use a skill | Only if its output is needed for the answer or a required check |
| Source order | Primary filings and official data → reputable reports → data providers → commentary |
| Review pass | Required for an investment thesis, anything shared with others, or conclusions resting on a forecast |
| Portfolio work | Always includes a risk step (`risk-manager` role) before alternatives are presented |
| Conflicting evidence | Prefer primary, more recent, consistently defined evidence; show the conflict |
| Personal advice requested | Present research alternatives and trade-offs; state that personal advice needs a licensed adviser |

Evidence types kept apart: *Reported fact*, *Reported figure*, *Calculated*,
*Assumption*, *Forecast*, *Interpretation*, *Unknown*.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Fiscal periods and currencies never mixed without disclosure.
- Macro history uses point-in-time data.
- News items carry publication time and verification status.
- Portfolio outputs separate measured from estimated exposure and list
  missing holdings or stale prices.

## Output

1. **Conclusion:** two to four sentences with confidence; research, not
   personal advice.
2. **Plan:** question, skills and roles used, those left out.
3. **Sources and capabilities:** documents, data, dates, limits.
4. **Findings by domain,** with evidence types and labels.
5. **Review pass** results.
6. **Conflicts and reconciliation.**
7. **Step log.**
8. **Missing information, assumptions, risks, limitations.**

## Limitations and failure conditions

- Without current sources, conclusions about recent events are not possible.
- The same assistant reviewing its own work is a weaker check than an
  outside reviewer.
- Results vary between hosts and models.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trading-research-coordinator`, `investment-thesis`,
  `risk-limits`, `research-report-writing`, `research-audit`,
  `forecast-outcome-review`, `evidence-ledger`
- Roles: `agents/fundamental-analyst/ROLE.md`, `agents/macro-analyst/ROLE.md`,
  `agents/portfolio-manager/ROLE.md`, `agents/risk-manager/ROLE.md`
- Templates: `templates/company-research.md`,
  `templates/investment-thesis.md`, `templates/macro-outlook.md`,
  `templates/market-analysis.md`, `templates/portfolio-report.md`,
  `templates/risk-report.md`
