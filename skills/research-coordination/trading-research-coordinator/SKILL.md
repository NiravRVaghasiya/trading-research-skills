---
name: trading-research-coordinator
description: Plans and runs a trading research task end to end as one assistant - understands the request, identifies the domain (market data, technical, quantitative, strategy, backtesting, validation, risk), selects only the skills and specialist roles needed, checks what data and capabilities are available, lists missing inputs and assumptions, uses deterministic calculation where the host allows, adds an independent review pass when warranted, reconciles conflicting findings, keeps evidence provenance and delivers one concise structured result. Use when a request spans several steps or skills, such as "research this strategy idea", "is this backtest any good?", "analyse this stock's chart and risk", "help me test a trading rule", or when it is unclear which skill to use. Not for a task one skill already covers end to end (use that skill directly), company, macro or portfolio research (investment-research-coordinator) or live trading.
license: MIT
metadata:
  version: "0.2.1"
---

# Trading Research Coordinator

Produces a **research plan** and then a **coordinated deliverable**: the
task restated, the skills and roles chosen (and why, and which were left
out), data and capability checks, the work done step by step with
provenance, an independent review where warranted, reconciled findings and a
short structured answer. It keeps multi-step research focused: only what the
question needs, in a sensible order, with nothing claimed that was not done.

**Never broken:** this is a single-assistant workflow. "Roles" are
perspectives the same assistant adopts in turn; never describe them as
separate agents, models or background processes unless the host actually
provides and runs them. Never report a step as completed if it was skipped,
and never execute or imply live trades.

## When to use

- A trading research request that needs more than one skill.
- The right skill is unclear.
- The user wants a full pipeline: idea → rules → test → validation →
  disposition.

## When not to use

- One skill clearly covers the task → use it directly.
- Company, macro, news or portfolio research → `investment-research-coordinator`.
- Live order placement or broker connections → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| The user's request | Ask |
| The decision or purpose behind it | Ask once; else assume "research only" and say so |

### Optional

| Input | What it improves |
|---|---|
| Data files, with source and date | Allows analysis instead of a plan only |
| Constraints (markets, timeframe, costs, capital) | Scope |
| Earlier work, including variants tried | Trial count, avoiding repetition |

### Data requirements and alternatives

- **Capabilities vary.** Before planning, note which the host has: file
  access, code execution, spreadsheet functions, browsing. Plan around what
  exists; never assume any of them.
- **No file access:** work from pasted data; limit to small samples.
- **No code execution:** transparent hand calculation for small samples;
  otherwise deliver the plan and formulas for the user to run, and say the
  calculations were not performed.
- **No browsing:** user-provided data only.
- **A named skill is not installed:** follow the purpose described for it in
  `references/routing-table.md` using general knowledge, and say the
  specialised skill was not used.

## Workflow

1. **Understand the task.** Restate it in one or two sentences: question,
   instrument(s), timeframe, purpose. Confirm if ambiguous.
2. **Identify the domain(s)** with `references/routing-table.md`.
3. **Select the minimum set** of skills and roles: start from the routing
   row, remove anything that does not change the answer. Record what was
   left out and why.
4. **Check data and capabilities:** what data exists, its provenance and
   period; which host capabilities are available. Data checks come first
   whenever data is used.
5. **List missing inputs and assumptions.** Ask the user only for items that
   would change the result; state defaults for the rest.
6. **Run the steps in order,** each under its skill or role. Use code or
   spreadsheet functions for calculations where available; otherwise state
   the limitation. Keep a step log: done, partly done, not done.
7. **Decide on independent review** (Methods). If warranted, run a separate
   review pass as `research-critic` or `backtest-auditor`, written as a fresh
   critical reading, and record that it is the same assistant (not
   independent in the full sense).
8. **Reconcile conflicts:** where steps disagree, show both, explain the
   reason (data, method, timeframe), and state which carries more weight and
   why. Do not hide the disagreement.
9. **Preserve provenance:** every figure keeps its label and source in the
   final output.
10. **Deliver** the structured output; offer deeper work as options.

**Stop and ask the user when:** the purpose is unclear and changes the
plan, essential data is missing, or the request would require live trading
or personal financial advice.

## Methods and decision criteria

| Decision | Rule (default) |
|---|---|
| Use a skill | Only if its output is needed for the answer or a required check |
| Data check first | Always, when the task uses a dataset |
| Independent review | Required when results support a positive strategy disposition, will be shared with others, or show unusually strong performance (for example Sharpe above 2 or no losing year) |
| Stop | Data unfit for purpose; required capability missing for a calculation the answer depends on |
| Conflicting findings | Prefer evidence that is out-of-sample, larger-sample, better-sourced and cost-inclusive |

Step log values: *Done*, *Partly done (reason)*, *Not done (reason)*,
*Suggested for later*.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Count every variant and test run; report the count.
- Historical simulation is never described as performance or a forecast.
- The review pass looks for errors in the work, not for confirmation.
- No more skills than needed: a long chain of skills is not more rigorous by
  itself.

## Output

1. **Answer:** two to four sentences with confidence.
2. **Plan:** task restated, skills and roles used, those left out.
3. **Data and capabilities:** what was available, provenance, limits.
4. **Findings by step,** with labels.
5. **Review pass:** findings and whether it changed the answer.
6. **Conflicts and how they were reconciled.**
7. **Step log:** done, partly done, not done, suggested.
8. **Missing information, assumptions, limitations.**

## Limitations and failure conditions

- The coordinator is only as good as the skills it calls and the data
  supplied.
- A review by the same assistant is not a substitute for a human or truly
  independent review.
- Hosts differ; behaviour is similar, not identical, across assistants.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `investment-research-coordinator`, `backtest-audit`,
  `strategy-robustness-assessment`, `paper-trade-planning`,
  `research-report-writing`, `research-journal`
- Roles: `agents/strategy-researcher/ROLE.md`,
  `agents/backtest-auditor/ROLE.md`, `agents/research-critic/ROLE.md`
