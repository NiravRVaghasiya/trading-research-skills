# Coordinating a "should I trade this?" request with one assistant

| Field | Value |
|---|---|
| Demonstrates | Skill `trading-research-coordinator` (0.1.0) with its routing table; roles Strategy Researcher, Technical Analyst, Backtest Auditor and Research Critic, played in turn by one assistant |
| Data | **Synthetic.** A user's summary of a made-up rule on a made-up stock: 12 trades, 10 winners, and the share of all 10-day windows that rose. No real security or result is described |
| Period and frequency | Daily bars, four synthetic years |
| Key assumptions | Host can read the pasted table but cannot run code; trades treated as independent for the rough check |
| How figures were produced | Binomial probabilities by hand from the formula shown, re-checked with a short Python calculation |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation.

## Scenario

"I buy this stock when RSI(14) closes below 25 and sell 10 days later. Over
four years that's 12 trades and 10 were winners. I tried RSI levels 20, 25,
30 and 35 and holding 5 or 10 days; this was the best. Should I start trading
it?"

## Walk-through

1. **Understand the task** (step 1). Restated: "Is the evidence for this
   RSI rule strong enough to move beyond research?" The user asked "should I
   trade it", which is a personal decision; the coordinator answers the
   research question and says so.
2. **Identify the domain** (step 2): strategy research and validation. Row
   "Research this strategy idea", with the review from row "Is this backtest
   any good?".
3. **Select the minimum set** (step 3).

| Used | Why |
|---|---|
| `strategy-hypothesis` | No mechanism was given |
| `strategy-rule-specification` | Entry at which price? Costs? Overlapping signals? |
| `backtest-audit` (as Backtest Auditor) | The claim rests on a backtest summary |
| `multiple-testing-adjustment` | Eight variants were tried |
| `trend-analysis`, `momentum-analysis` (as Technical Analyst) | The user also asked what the chart shows now |

| Left out | Why |
|---|---|
| `walk-forward-validation`, `parameter-sensitivity` | Need the trade-level data and code; suggested for later |
| `position-sizing` | Sizing comes after evidence, not before |
| Macro and news skills | Not part of the question |

4. **Check data and capabilities** (step 4). Supplied: a summary table, not
   prices or trades. No code execution. So: no re-computation of the
   backtest; audit areas needing trades are *Not auditable*.
5. **Missing inputs and assumptions** (step 5). Asked: trade list, entry
   price convention (close of the signal bar or next open), costs. Assumed
   until answered: next-open entry, no costs included (so results are
   gross).
6. **Run the steps** (step 6).
   - *Hypothesis:* the user's mechanism, once asked, is "short-term
     overreaction". Falsified if forward returns after low RSI are no better
     than after all days.
   - *Rough significance (Derived, by hand):* in the same four years, 55% of
     all 10-day windows rose (*User-provided*). If entry were no better than
     random, the chance of 10 or more winners in 12 is
     Σ C(12,k)·0.55^k·0.45^(12−k) for k = 10..12 ≈ 4.2%.
   - *Trials:* eight variants were tried. The chance that at least one of
     eight no-skill variants shows a result this good is about
     1 − (1 − 0.042)^8 ≈ 29%. (Variants share trades, so this is a rough
     bound, not an exact figure.)
7. **Review pass** (step 7), as Backtest Auditor, same assistant, recorded
   as not independent.

| Audit area | Status |
|---|---|
| Data provenance | *Not auditable*: source not given |
| Signal timing | *Failed until clarified*: entry price convention unknown |
| Costs | *Failed*: none included |
| Sample size | *Failed*: 12 trades |
| Parameter selection | *Failed*: best of eight, chosen in-sample |
| Out-of-sample | *Not done*: no reserved data |
| Reproducibility | *Not auditable*: no trades or code |

8. **Reconcile conflicts** (step 8). The Technical Analyst pass found RSI
   currently at 23, "oversold" by the usual reading; the audit found no
   reliable evidence that this signal works for this stock. Both stand: the
   first describes today's chart, the second judges the rule. The audit
   carries the decision about the rule.
9. **Provenance** (step 9): every figure above is labelled.

## Output

| Item | Entry |
|---|---|
| Answer | **Insufficient evidence.** 10 of 12 winners looks strong, but after eight variants a result this good would appear by chance about three times in ten, before costs. This answers the research question; whether to trade is your decision |
| Plan | Hypothesis → rules → audit → trial adjustment; technical description of the current chart |
| Data and capabilities | Summary table only; no code execution; backtest not re-computed |
| Review pass | Five areas failed or not auditable; same-assistant review |
| Conflict | Chart is oversold now (description); rule is unproven (evidence) |
| Step log | Hypothesis: *Done*. Rules: *Partly done* (entry convention open). Audit: *Partly done*. Trial adjustment: *Done*, rough. Walk-forward, sensitivity, costs: *Suggested for later* |
| Next steps offered | Share trades and prices; fix entry convention and costs; reserve the most recent year; paper-trade only after a planned out-of-sample test |
| Limitations | Binomial check ignores overlapping trades and changing base rates |

## What to notice

- **The coordinator chose few skills.** It left out sizing and validation
  steps that could not run, and said so.
- **"Roles" were passes by one assistant.** The audit is recorded as not
  independent.
- **The trial count changed the answer.** 4% for one test became about 29%
  for the best of eight.
- **Two findings that look opposed were both kept,** each in its place.
