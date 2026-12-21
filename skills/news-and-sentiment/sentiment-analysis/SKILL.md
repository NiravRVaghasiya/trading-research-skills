---
name: sentiment-analysis
description: Measures and interprets market sentiment from text (news, filings, earnings-call transcripts, social media) and from market and survey indicators (investor surveys, positioning reports, put-call ratios, implied volatility, fund flows), with a stated scoring method, finance-specific word lists, sample and bias checks, and point-in-time timing; and tests whether a sentiment signal adds information rather than just describing past returns. Use when a user asks "what is the sentiment on X?", "is the market too bullish?", "score the tone of this transcript", "is positioning crowded?" or wants a sentiment indicator for research. Not for checking whether a story is true (source-verification), collecting news (news-research) or trading on sentiment without validation.
license: MIT
metadata:
  version: "0.1.1"
---

# Sentiment Analysis

Produces a **sentiment reading**: what the chosen measures show, how they are
calculated, how extreme they are against their own history, what biases
affect them, and what (if anything) the evidence says about their link to
later returns. Sentiment often follows prices rather than leading them, so
the reading always separates description from prediction.

**Never broken:** the scoring method, sample and time window are stated with
every score. A score from an undisclosed method or an unrepresentative
sample is not reported as "market sentiment".

## When to use

- Scoring the tone of documents or a set of news items.
- Reading survey or positioning indicators.
- Building or reviewing a sentiment indicator for research.

## When not to use

- Is a story true? → `source-verification`.
- What happened? → `news-research`.
- A trading rule from sentiment → `strategy-hypothesis`, then validation
  skills; this skill supplies the measure.

## Inputs

### Required

| Input | If missing |
|---|---|
| The texts, or the indicator values, with dates | Stop and ask |
| The question: describe, compare, or test for predictive value | Ask; default to describe |

### Optional

| Input | What it improves |
|---|---|
| History of the same measure (several years) | Extremes against history |
| Prices or returns for the same dates | Test of lead or lag |
| A finance-specific word list or scored model the user prefers | Consistency with their research |

### Data requirements and alternatives

- **Code available:** score texts with a stated word list or model; compute
  z-scores and percentiles.
- **No code:** score a small number of texts by hand with the rubric in
  `references/sentiment-measures.md`; state that it is a judgement score.
- **No browsing:** works from supplied texts and indicator values only.
- Never estimate social-media sentiment without the posts themselves.
- **No file access:** the user pastes the texts or indicator values and says
  how the sample was chosen.

## Workflow

1. **Define the measure:** text tone, survey, positioning, options or flows
   (`references/sentiment-measures.md`). One measure per question unless
   comparing.
2. **Record the sample:** sources, number of items, time window, language,
   how items were selected. Note who is and is not represented.
3. **Score:** state the method (word list, model, rubric) and its version.
   For text, use a finance-specific word list; general-purpose lists misread
   words such as "liability" or "tax".
4. **Normalise:** against the measure's own history (z-score or percentile),
   using only data available up to each date.
5. **Check biases:** duplicates, bots, one outlet dominating, a change in the
   number of items, a change in the method.
6. **Relate to prices:** compare sentiment changes with **prior** returns
   first. If sentiment mostly follows returns, say so.
7. **Test predictive value only if asked:** later returns by sentiment
   bucket, with sample size, overlap, costs and multiple-testing caveats.
8. **Report** the reading with confidence.

**Stop and ask the user when:** the sample is tiny or obviously one-sided,
or the user wants a buy or sell call from sentiment alone.

## Methods and decision criteria

```text
Net tone (word list) = (positive words − negative words) ÷ total words
Z-score at t          = (value_t − mean of previous N values) ÷ s.d. of previous N values
Bull-bear spread      = % bullish − % bearish   (survey)
```

| Reading | Rule (default) | User can change? |
|---|---|---|
| Extreme | |z| ≥ 2 against the previous 3 years, or outside the 5th-95th percentile | Yes |
| Follows prices | Correlation of sentiment change with prior 1-month return stronger than with next 1-month return | Yes |
| Too few items | Fewer than 30 texts in the window for a text score | Yes |
| Contrarian claim | Allowed only with a stated, tested rule; otherwise *Interpretation* | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Point-in-time: positioning reports and surveys are published after the
  date they describe; use publication dates in any test.
- Language models and word lists differ in scores; never compare scores
  produced by different methods.
- Social media samples can be manipulated and are not representative.
- Counting several measures that all react to the same price move as
  independent evidence is double counting.

## Output

1. **Reading:** one line, with confidence.
2. **Measure and method:** definition, word list or model, version.
3. **Sample:** sources, count, window, selection, gaps.
4. **Scores:** latest, history percentile or z-score, change.
5. **Bias checks.**
6. **Relationship to prices:** leads, lags or unknown.
7. **Predictive test,** if requested, with caveats.
8. **Limitations.**

## Limitations and failure conditions

- Sentiment measures are noisy and often explained by recent returns.
- Extremes can last a long time; a "too bullish" reading has weak timing.
- Text-scoring methods miss sarcasm, context and negation.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `news-research`, `source-verification`, `signal-evaluation`,
  `multiple-testing-adjustment`
