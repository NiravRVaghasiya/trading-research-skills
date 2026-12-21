---
name: backtest-audit
description: Audits a finished backtest skeptically and independently - data provenance, sample size, signal timing, execution, fees and slippage, survivorship and look-ahead bias, parameter selection, out-of-sample integrity, benchmark, statistical uncertainty and reproducibility - separating tests that were completed from those only claimed or suggested, and ends with one evidence-based disposition instead of a score. Use when a user asks "audit this backtest", "can I trust these results?", "what's wrong with this strategy report?" or before paper trading. Not for running stress tests (strategy-robustness-assessment), rebuilding the ledger (backtest-accounting-review) or writing the report (backtest-reporting).
license: MIT
metadata:
  version: "0.1.2"
---

# Backtest Audit

Produces an **audit report**: what was verified, what was found, what could not
be checked, and what the evidence therefore supports. The auditor assumes that
the result may be wrong and looks for the reason.

**Never broken:** a claim is not evidence. Anything the auditor did not see or
recompute is recorded as *claimed*, *suggested* or *not verifiable*, never as
passed.

## When to use

- Before relying on a backtest, one's own or someone else's.
- Before a strategy moves to paper trading.
- A report looks unusually good.

## When not to use

- No backtest exists yet → `backtest-design`.
- Only the money in the ledger is in doubt → `backtest-accounting-review`.
- The user wants the tests run, not reviewed →
  `strategy-robustness-assessment` and the individual validation skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| The reported result and the rules that produced it | Stop and ask; a result without rules cannot be audited |
| Who built it, and who is auditing | Ask; sets the independence level |

### Optional

| Input | What it improves |
|---|---|
| Trade list, returns, price data | Recalculation instead of reading |
| Code or spreadsheet | Timing and reproduction checks |
| Development log: versions, parameters, dates examined | Selection and out-of-sample integrity |
| Earlier validation outputs | Counted as evidence if they can be inspected |

### Data requirements and alternatives

- **Can run code:** recompute headline figures, trace trades, rerun.
- **Spreadsheet:** recompute from the trade list; trace trades by hand.
- **Neither:** audit the documents. Most areas will read *not verifiable* and
  the disposition cannot exceed *Exploratory result*.
- **No file access:** the user pastes the report, rules and ten sample trades.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **State the independence level** (Methods).
2. **List the claims** to be audited, word for word, with their numbers.
3. **Inventory the evidence** received and what is absent.
4. **Look for voiding faults first:** look-ahead, impossible fills, today's
   survivors only, omitted costs. Trace at least five trades from signal to
   fill: the best, the worst and three at random.
5. **Work through the eleven areas** using `references/audit-checklist.md`.
   Give each a status and cite the evidence.
6. **Recompute** at least the total return, maximum drawdown, trade count and
   Sharpe ratio. Record differences.
7. **Sort the statistical tests** into completed, claimed, suggested and not
   applicable.
8. **Write findings** with severity, evidence, effect and remedy.
9. **Assign the disposition** by the rules below, in order.
10. **List the fewest actions** that could change the disposition.

**Stop and ask the user when:** a voiding fault is found (report it before
continuing), or requested evidence is refused. Record the refusal.

## Methods and decision criteria

**Independence**

| Level | Meaning | Highest disposition |
|---|---|---|
| Independent | Auditor had no part in the strategy or test | Any |
| Separate pass | Same person or assistant, reviewing afresh from the files | Promising but unvalidated |
| Self-review | Same conversation or session that built it | Exploratory result |

An AI assistant that helped to build the backtest is not independent, even if
asked to act as an auditor. Say so.

**Area status:** *Pass* (verified, how), *Concern* (weakness, size stated),
*Fail* (fault shown), *Not verifiable* (what is missing), *N/A* (why).

**Status of tests**

| Status | Meaning |
|---|---|
| Completed | The auditor ran it, or inspected its inputs and output |
| Claimed | Reported by the author; evidence not seen |
| Suggested | Recommended; nobody has run it |
| Not applicable | The test does not fit; reason given |

**Severity**

| Severity | Meaning | Examples |
|---|---|---|
| Voiding | Result cannot be used as evidence | Look-ahead; fills outside the bar; ledger does not reconcile; costs omitted at high turnover |
| Major | Could change the conclusion | Unknown trial count; reused holdout; price index as benchmark |
| Minor | Would not change it | Missing label; rounding |

**Disposition: take the first row that applies**

| Order | Condition | Disposition |
|---|---|---|
| 1 | A voiding fault; or a completed test shows the effect gone after realistic costs, a one-bar delay, or on clean unseen data | **Rejected or not robust** |
| 2 | Under about 30 independent trades; or data source, signal timing or costs *not verifiable* | **Insufficient evidence** |
| 3 | Trial count unknown; stress tests mostly not run; or the interval includes zero after allowing for trials | **Exploratory result** |
| 4 | Stress tests survived, trials counted, no *Fail*; but no clean out-of-sample test, or audit not independent | **Promising but unvalidated** |
| 5 | All areas *Pass* or minor *Concern*; clean out-of-sample test completed; figures reproduced; audit independent | **Provisionally robust under stated assumptions** |

Row 1 rejects this **result**. If the fault can be repaired, the idea may be
tested again as a new version with a new trial count. After row 5, list the
assumptions the conclusion depends on.

**Scores.** None by default. If the user requires one, show every area, its
status, evidence and weight, and state that the total hides a single voiding
fault.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Absence of findings is reported with the share of trades, dates and areas
  that were examined.
- Look for evidence **against** the result first. Record the search.
- Do not repair the backtest during the audit; describe the remedy.
- Findings concern the work, not its author.
- Always state that the result is a historical simulation, not live
  performance or a forecast.

## Output

**Backtest audit report**

1. **Disposition,** the row that decided it, and the most serious finding.
2. **Scope:** version, period, files seen, independence level, date.
3. **Claims audited** and recomputed values.
4. **Area table:** eleven areas, status, evidence.
5. **Test table:** completed, claimed, suggested, not applicable.
6. **Findings:** severity, evidence with location, effect, remedy.
7. **Not verifiable** and what would be needed.
8. **Assumptions** on which the disposition rests.
9. **Next actions,** fewest first.
10. **Limitations of the audit.**

## Limitations and failure conditions

- An audit finds errors; it cannot prove that none remain.
- Undisclosed trials cannot be detected from a finished report.
- Even the highest disposition describes the past under stated assumptions.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-robustness-assessment`, `backtest-accounting-review`,
  `out-of-sample-validation`, `multiple-testing-adjustment`,
  `bootstrap-confidence-intervals`, `data-provenance-freshness`,
  `research-audit`
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
