---
name: investment-thesis
description: Turns company research into a written, testable investment thesis - what the market price implies, where the research differs and why, the few drivers that decide the outcome, catalysts with dates, risks, bear, base and bull values, evidence that would prove the thesis wrong, and indicators to monitor - kept separate from any personal recommendation. Use when a user asks "what's the investment case?", "write a thesis", "bull and bear case", "why would this stock go up?" or wants research pulled together. Not for the underlying analyses (financial-statement-analysis, dcf-valuation and others), portfolio sizing or personalised advice.
license: MIT
metadata:
  version: "0.1.2"
---

# Investment Thesis Development

Produces a **thesis document** that someone else could check later: what must be
true for the view to be right, how the price already reflects it, and what
evidence would show it is wrong. A good thesis can fail clearly; a vague one
never fails and so never teaches anything.

**Never broken:** the thesis is research, not a personal recommendation. It
never says the user should buy, sell or hold, and never promises a return.

## When to use

- At the end of company research, to pull findings together.
- Reviewing an existing thesis against new results.
- Writing the case for and against a holding the user already has.

## When not to use

- The research is not done: run the relevant skills first and list them.
- How much to own → `portfolio-construction`, `position-sizing`.
- The user wants a personal decision: explain that suitability depends on their
  circumstances, which this research does not assess.

## Inputs

### Required

| Input | If missing |
|---|---|
| Completed research: at least statements, quality, valuation | List what is missing and mark the thesis *Incomplete* |
| Current price with date | Ask; the thesis is about value relative to price |

### Optional

| Input | What it improves |
|---|---|
| The user's own view and reasoning | The thesis tests their view, not the assistant's |
| Consensus expectations with source and date | Defines where the view differs |
| Dated upcoming events | Catalysts |

### Data requirements and alternatives

- Uses outputs of other skills; needs no extra data access.
- **No browsing:** catalysts and consensus only if supplied.
- **No file access:** the user pastes the outputs of the earlier research and
  the price with its date.
- **No code execution:** not needed; scenario values are short arithmetic from
  the valuation outputs.

## Workflow

1. **State the question:** company, price and date, horizon.
2. **What the price implies:** from a reverse DCF or multiples, in plain terms.
3. **Where the view differs:** at most three points, each a specific claim about
   a driver, with the evidence.
4. **Key drivers:** the two or three variables that decide value; their base,
   bear and bull values.
5. **Values by scenario:** per-share value for each; probabilities only if the
   user agrees to them.
6. **Catalysts:** events that could reveal the truth, with expected dates and
   source.
7. **Risks:** what could go wrong that the scenarios do not cover.
8. **Disconfirming evidence:** specific, observable results that would show the
   thesis is wrong, written before they are known.
9. **Monitoring list:** indicators and when they are published.
10. **Conclusion:** one of the research conclusions in Methods, and a review
    date.

**Stop and ask the user when:** they want a recommendation, or the research
behind a key driver is missing.

## Methods and decision criteria

| Research conclusion | Meaning |
|---|---|
| Price above most research values | The price requires assumptions beyond the research's bull case |
| Price within the range | No clear difference from expectations |
| Price below most research values | The research's bear case is above the price, if its assumptions hold |
| Incomplete | Key research missing; no conclusion |

*Synthetic example:* price 28.00. DCF base 15.32 (range 12.38-20.64 in the
sensitivity table); peer multiples 17.89-26.51; reverse DCF needs about 29% growth
a year for five years. Conclusion: *Price above most research values*.
Disconfirming evidence for that view: two years of organic growth above 20% with
receivable days back below 65.

A good disconfirming statement is specific, observable, dated and decided in
advance. "If things get worse" is not one.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Write the bear case as carefully as the bull case.
- Confirmation bias: list the strongest evidence against the view first.
- No target prices presented as forecasts of the share price; values are
  estimates under assumptions.
- Date the thesis; a thesis older than the latest results is *Stale*.

## Output

Use `templates/investment-thesis.md` if available; otherwise:

1. **Summary:** conclusion, price, date, horizon, the main point of difference.
2. **What the price implies.**
3. **Points of difference** with evidence.
4. **Drivers and scenario values.**
5. **Catalysts** with dates.
6. **Risks.**
7. **Disconfirming evidence** and monitoring list.
8. **Missing research and limitations.**
9. **Statement:** research only; not a personal recommendation.

## Limitations and failure conditions

- A thesis organises judgement; it does not remove uncertainty.
- Markets may take longer than any horizon to reflect value, or never do.
- Research based on public information competes with everyone else's.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `dcf-valuation`, `valuation-multiples`, `earnings-quality`,
  `competitive-positioning`
- Template: `templates/investment-thesis.md`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
