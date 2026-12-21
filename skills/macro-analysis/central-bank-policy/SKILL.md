---
name: central-bank-policy
description: Analyses central-bank monetary policy - the policy rate, balance-sheet policy, the stated mandate and reaction function, official statements, minutes and projections, and the policy path priced in money-market futures or overnight index swaps - and compares the market-implied path with the bank's own guidance and the data. Use when a user asks "will the Fed, ECB or Bank of England cut or hike?", "what is priced in?", "was that statement hawkish or dovish?" or "how did policy change?". Not for reading the economic data itself (macro-indicator-analysis), the whole yield curve (rates-yield-curve) or predicting a decision with certainty.
license: MIT
metadata:
  version: "0.1.1"
---

# Central-Bank Policy Analysis

Produces a **policy assessment**: where policy stands, what the bank says it
will do and why, what markets price, where the two differ, and what data
would change the outlook. Policy decisions are made by committees that react
to data; the assessment describes conditional paths, not certainties.

**Never broken:** quotations, decisions, dates and projections come only from
an official document the user supplied or the assistant retrieved and cites.
Never paraphrase a statement as a quotation or recall one from memory.

## When to use

- Before or after a policy meeting.
- "What does the market expect?"
- Comparing the language of two statements.
- Explaining how policy has changed over a period.

## When not to use

- Reading inflation or jobs data → `macro-indicator-analysis`.
- Bond yields beyond the policy-sensitive front end → `rates-yield-curve`.
- Market reaction scenarios for a coming meeting → `event-impact-scenarios`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Which central bank and the question | Ask |
| Current policy rate and date of last change | Ask; else *Unavailable*, and stop if the question is about the next move |

### Optional

| Input | What it improves |
|---|---|
| Latest statement, minutes, press-conference transcript, projections, each dated | Guidance and reaction function |
| Earlier statement for comparison | Change in language |
| Futures or swap prices with timestamp | Market-implied path |
| Recent inflation, labour and growth data | Data against the mandate |

### Data requirements and alternatives

- **No browsing:** works from documents and prices the user supplies. Central
  banks publish statements, minutes and calendars on their own websites; these
  are optional sources.
- **No market prices:** describe guidance and data only, and say the
  market-implied path is *Unavailable*.
- **No code:** the implied-path arithmetic is simple by hand.
- **No file access:** the user pastes statement or minutes excerpts and market
  rates with their dates.

## Workflow

1. **Record the setting:** bank, mandate (inflation target, employment or
   other), policy rate, balance-sheet stance, next meeting date.
2. **Read the latest official communication:** decision, vote split,
   forward guidance, risks named, projections. Quote only cited text.
3. **Compare with the previous communication:** what words were added,
   removed or changed. Report wording changes as facts and their meaning as
   interpretation.
4. **Estimate the reaction function:** what the bank has said it responds to;
   check a simple policy rule as a cross-reference only (Methods,
   `references/policy-tools-and-pricing.md`).
5. **Derive the market-implied path** from supplied prices, with timestamp.
6. **Compare** the implied path, the bank's own projections and the data.
   Name the gap and what would close it.
7. **List upcoming catalysts:** meetings, key data releases, speeches.
8. **Write conditional scenarios,** not a single prediction.

**Stop and ask the user when:** prices or documents have no date, or the user
wants a firm prediction of a decision.

## Methods and decision criteria

```text
Futures-implied rate (contracts quoted as 100 − rate):  implied = 100 − price
Probability of a move of size Δ at the next meeting (simplified)
  ≈ (implied rate after the meeting − current rate) ÷ Δ
Taylor-type rule (cross-check only):
  i = r* + π + 0.5 (π − π*) + 0.5 × output gap
```

| Finding | Reading (default) |
|---|---|
| Market path within one usual move (for example 25 basis points) of the bank's projections | Broadly aligned |
| Gap larger than one move for the next 12 months | Name it; list which data would close it |
| Language changes in the risk assessment | Stronger signal than changes in descriptive text |
| Rule-based rate far from the actual rate | Shows the bank's discretion or a different r*, not an error |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Separate **official statements** (quoted, cited), **market pricing**
  (timestamped), **data** and **interpretation**.
- "Hawkish" and "dovish" are interpretations; show the wording behind them.
- Implied paths include risk premiums; they are not pure expectations.
- A speech by one committee member is not the committee's view.
- Historical policy analysis uses the information available before each
  meeting, not later revised data.

## Output

1. **Summary:** where policy stands and the main gap between bank and market.
2. **Setting:** mandate, rate, balance sheet, next meeting.
3. **Official guidance** with citations and dates.
4. **Language changes** from the previous communication.
5. **Market-implied path** with timestamp and method.
6. **Comparison** with projections and data.
7. **Catalysts and conditional scenarios.**
8. **Limitations.**

## Limitations and failure conditions

- Central banks change reaction functions, especially in crises.
- Market-implied probabilities from futures are approximations: meeting
  timing within a contract month, risk premiums and liquidity distort them.
- Rule estimates depend on unobservable inputs (neutral rate, output gap).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `macro-indicator-analysis`, `rates-yield-curve`,
  `credit-liquidity-conditions`, `event-impact-scenarios`
