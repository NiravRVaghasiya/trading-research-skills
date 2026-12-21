---
name: forecast-outcome-review
description: Logs forecasts so they can be scored and then compares them with what happened - each forecast written with a resolvable question, a deadline, a resolution source and a probability or interval; scored with the Brier score against a base-rate forecast, calibration by probability bucket, and interval coverage for numeric forecasts; with unresolved and ambiguous forecasts counted, not dropped, and small-sample limits stated. Use when a user asks "how good have my forecasts been?", "track my predictions", "was my macro call right?", "score my forecasts", "am I overconfident?" or wants to compare past views with outcomes. Not for building forecasts (the domain skills), reviewing a decision's process (research-decision-review) or reviewing a trade (trade-review).
license: MIT
metadata:
  version: "0.1.0"
---

# Forecast and Outcome Review

Keeps a **forecast log** and produces a **forecast review**: how well past
forecasts matched outcomes, scored with standard measures, and whether the
stated confidence was justified. Vague forecasts cannot be scored, so most of
the work is in logging them properly at the time they are made.

**Never broken:** forecasts are never edited after they are made, and none
is dropped from the score because it was wrong, unclear or inconvenient.
Unresolvable forecasts are counted and reported separately.

## When to use

- Recording a market, macro, company or event forecast so it can be scored.
- Periodic reviews of a forecast record.
- Checking whether stated probabilities match how often things happened.

## When not to use

- Making the forecast → the relevant domain skill (for example
  `event-impact-scenarios`, `business-cycle-analysis`).
- Judging whether a decision was well made → `research-decision-review`.
- A single trade → `trade-review`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Forecasts with the date made, the question, deadline and probability or interval | What is scored | Ask; a forecast without them is logged as *Unscoreable* |
| Outcomes with their source and date | Scoring | Ask; unresolved ones are listed as *Pending* |

### Optional

| Input | What it improves |
|---|---|
| Base rates for the question type | Reference score |
| Rationale written with each forecast | Learning which reasoning worked |
| Other forecasters' or market-implied probabilities at the time | Comparison |

### Data requirements and alternatives

- **If files can be written:** one forecast log document. **Otherwise:**
  output rows for the user to save.
- **No code execution:** Brier scores and bucket counts fit a spreadsheet:
  `=AVERAGE((p_range-o_range)^2)` (array formula in some programs; locales
  with decimal commas use `;`).
- **No browsing:** outcomes come from the user, with their source.

## Workflow

1. **Log new forecasts** (Methods): each must be resolvable by a stated
   source on a stated date. Rewrite vague ones with the user ("rates will
   fall" → "policy rate below 3.00% on 2027-06-30, per the central bank's
   announcement; probability 60%"). Record the time made.
2. **Resolve due forecasts:** outcome (1 if it happened, 0 if not; or the
   numeric value), source, date. Ambiguous resolutions are marked
   *Ambiguous* with the reason; they are not scored but are counted.
3. **Score binary forecasts:** Brier score; reference Brier score from a
   base-rate forecast; skill score.
4. **Calibration:** group by stated probability (for example 0-20%, 20-40%,
   ...); in each group compare the average stated probability with the
   share that happened, with the count.
5. **Numeric forecasts:** share of outcomes inside the stated intervals
   against the stated coverage (an 80% interval should contain about 80%);
   average error and its sign (bias).
6. **Learn from rationales:** for the largest misses, compare the rationale
   with what happened. Judge the reasoning with the information available
   at the time.
7. **Sample-size statement** (Methods).

**Stop and ask the user when:** a forecast's wording allows more than one
resolution; or the user wants to exclude a forecast from the score (explain
why it stays; it may be reported in a separate column if they insist).

## Methods and decision criteria

| Measure | Formula | Reading |
|---|---|---|
| Brier score (BS) | Mean of (p - o)² over binary forecasts, p the stated probability, o 1 or 0 | 0 is perfect; 0.25 is always saying 50% |
| Reference score | BS of always forecasting the base rate | What no skill achieves |
| Brier skill score | 1 - BS ÷ reference BS | Above 0: better than the base rate |
| Interval coverage | Share of outcomes inside stated intervals | Compare with stated coverage |
| Bias | Mean (forecast - outcome) for numeric forecasts | Sign shows a lean |

**Worked check:** four forecasts with p = 0.8, 0.6, 0.3, 0.9 and outcomes
1, 0, 0, 1. Squared errors 0.04, 0.36, 0.09, 0.01; BS = 0.50 ÷ 4 = 0.125.
Against a 50% reference (BS 0.25), skill score = 1 - 0.125 ÷ 0.25 = 0.50.

| Resolved binary forecasts | What may be said |
|---|---|
| Under 20 | Describe only; calibration buckets are not meaningful |
| 20-99 | Overall score with caution; coarse buckets |
| 100 or more | Calibration by bucket |

These thresholds are illustrative defaults; the user can change them.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Hindsight bias:** score against the forecast as written, never against
  a "what I really meant" version.
- **Selection:** count all forecasts in the log, not only memorable ones.
- Easy forecasts inflate scores; report the base rate beside the score.
- Market-implied probabilities from prices include risk premia; label them
  as market-implied, not as true probabilities.

## Output

1. **Summary:** forecasts made, resolved, pending, ambiguous, unscoreable;
   Brier score, reference, skill score; coverage; sample-size statement.
2. **Calibration table:** bucket, count, average stated probability, share
   that happened.
3. **Numeric forecasts:** coverage and bias.
4. **Largest misses** and what the rationale missed.
5. **Log rows** added or resolved.

## Limitations and failure conditions

- Few forecasts cannot show skill; most personal logs are too small for
  calibration buckets.
- A good score on easy questions says little; compare like with like.
- Scores measure forecasts, not whether acting on them would have made money.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `research-decision-review`, `event-impact-scenarios`,
  `business-cycle-analysis`, `central-bank-policy`, `evidence-ledger`
