---
name: strategy-ideation
description: Generates and screens trading or investment strategy ideas from an observation, a paper, a market or a user's constraints, turning each into a one-line mechanism with the data it needs, then ranking a short list by plausibility, testability, cost hurdle and overlap with ideas already tried. Keeps an idea log so every idea counts towards multiple testing. Use when a user asks "what strategies could I research?", "give me trading ideas to test", "is this idea worth testing?" or wants to brainstorm systematically. Not for writing the formal hypothesis (strategy-hypothesis), exact rules (strategy-rule-specification) or trade recommendations.
license: MIT
metadata:
  version: "0.1.0"
---

# Strategy Ideation

Produces a **screened short list of research ideas**: each with a reason it
might work, the data needed to test it, and the most likely reason it will
fail. Ideas are cheap; testing is expensive, and every idea tested raises the
chance that one looks good by luck. The value lies in discarding weak ideas
before any data is touched.

**Never broken:** an idea is a candidate for research, never a
recommendation, and no performance figure is attached to it unless it comes
from a named source.

## When to use

- "What could I research with daily data on index funds?"
- "I noticed that X tends to happen after Y. Is that worth testing?"
- Turning a paper, article or observation into candidate ideas.

## When not to use

- One idea is already chosen → `strategy-hypothesis`.
- Choosing among families in depth → `strategy-family-research`.
- "What should I buy?" → outside this bundle; offer research instead.

## Inputs

### Required

| Input | If missing |
|---|---|
| Starting point: an observation, source, market or theme | Ask for one; otherwise start from the user's data and constraints |
| Data the user can actually obtain | Ask; without it, testability cannot be scored |

### Optional

| Input | What it improves |
|---|---|
| Constraints: long only, holding period, time available, costs, capital size | Removes ideas the user could never run |
| Ideas already tried, with outcomes | Avoids repeats; keeps the trial count honest |

### Data requirements and alternatives

- No market data is needed. **No file access:** the user describes their data
  in a sentence or two.
- **No code execution:** nothing here needs it.
- **No browsing:** work from general knowledge and label it as such. Do not
  cite a paper from memory as if it had been checked: write "recalled, not
  verified" or leave it out.

## Workflow

1. **Record the constraints.** Markets, frequency, holding period, shorting,
   leverage, costs, data history, and time the user can spend.
2. **Record how the idea arose.** If it came from looking at a chart or data
   set, name that data and period: it can no longer serve as independent
   evidence for the idea.
3. **Generate 5-10 candidates** by asking, for the starting point: *who is on
   the other side of this trade, and why would they accept worse terms?* Use
   the source table in Methods to widen the search.
4. **Write each as one line:** "When [observable condition], [asset] tends to
   [direction] over [horizon], because [mechanism]." Drop any without a
   "because".
5. **Screen** with the pass/fail questions, then score the survivors.
6. **Merge near-duplicates.** Two ideas that would hold similar positions at
   similar times are one idea with two parameter settings.
7. **Short-list at most three**, with the cheapest decisive test for each.
8. **Update the idea log,** including the discarded ideas and the reason.

**Stop and ask the user when:** no idea survives the screen with their data
(say so; do not lower the bar silently), or the request is for a trade tip.

## Methods and decision criteria

**Where a return could come from**

| Source | Question to ask | Example mechanism |
|---|---|---|
| Risk premium | What unpleasant risk is the holder paid for? | Losses that arrive in bad times |
| Behaviour | Which common mistake, and why does it persist? | Slow reaction to news |
| Structure or constraint | Who must trade regardless of price? | Index changes, month-end flows |
| Liquidity provision | Who pays for immediacy? | Rebound after forced selling |
| Information or speed | What is known earlier, and is it legal and available? | Usually not available to this user |

**Screen (any "no" removes the idea)**

1. Is there a mechanism other than "it worked in the past"?
2. Is the condition observable before the trade, with data the user has?
3. Could it produce at least about 30 independent occurrences in the
   available history? (Fewer can be studied, but barely tested.)
4. Is the expected move per trade clearly larger than a round trip of costs?
5. Can the user hold the positions it requires?

**Score survivors 0-2 on each; show the scores, not only the total**

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Mechanism | Vague | Plausible | Specific, with a named counterparty |
| Testability | Few events or weak data | Adequate | Many independent events, clean data |
| Cost margin | Near costs | 2-4× costs | Above 4× costs |
| Novelty to this user | Already tried | Variant | New |

Cost margin uses an *Estimated* move size; say what it is based on.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Data snooping starts here: count every idea considered, not only those
  tested.
- Separate "popular" from "supported". Wide publication may mean the effect
  has weakened.
- Never invent a paper, author or past return to make an idea look credible.

## Output

1. **Constraints** used.
2. **Candidate table:** one-line idea, source of return, data needed, screen
   result, scores, main reason it may fail.
3. **Short list (max three)** with the first decisive test for each.
4. **Idea log entry:** date, number considered, number kept, origin data.
5. **Limitations and next step** (`strategy-hypothesis`).

## Limitations and failure conditions

- Plausible stories are easy to write for things that are not true. A good
  mechanism earns a test, not belief.
- Scores are judgements for ordering work; they are not evidence.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-hypothesis`, `strategy-family-research`,
  `strategy-documentation`
- Catalogue: `strategies/README.md`
