# Sentiment measures

| Field | Value |
|---|---|
| Scope | Kinds of sentiment measure, how each is built, and its main biases |
| Used by | `sentiment-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Measures

| Kind | Examples | Timing | Main bias |
|---|---|---|---|
| Text tone | News, filings, earnings-call transcripts | At publication | Method-dependent; selection of sources |
| Social media | Posts and messages | Real time | Bots, manipulation, unrepresentative users |
| Investor surveys | Weekly or monthly bullish/bearish surveys of individuals or advisers | Published after the survey | Small or self-selected samples |
| Positioning | Regulator or exchange reports of futures positions by trader type (for example the US CFTC Commitments of Traders report) | Published days after the position date | Category definitions; hedgers versus speculators |
| Options | Put-call volume ratio, skew, implied volatility indices | Real time | Hedging demand, not only views |
| Flows | Fund inflows and outflows | Weekly or monthly, lagged | Follows performance |

## Text scoring

**Word lists.** General-purpose sentiment lists classify many finance words
wrongly (for example "liability", "tax" or "cost" as negative).
Finance-specific lists exist: Loughran, T. and McDonald, B. (2011). "When Is a
Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks."
*Journal of Finance*, 66(1), 35-65.

**Models.** A language model can score tone, but the score depends on the
model, version and instructions. Record all three, and keep them fixed for
any comparison over time.

**Hand rubric (small samples, no code):**

| Score | Meaning |
|---|---|
| +2 | Clearly positive news or language about results or outlook |
| +1 | Mildly positive |
| 0 | Neutral or mixed |
| −1 | Mildly negative |
| −2 | Clearly negative |

Score each item, report the average and the count, and label the score
*Estimated (judgement)*.

## Worked example (*Synthetic*)

A transcript has 5,000 words: 60 positive and 90 negative on a finance word
list. Net tone = (60 − 90) ÷ 5,000 = −0.6%. The company's previous 12 calls
averaged −0.2% with standard deviation 0.15%. z = (−0.6 − (−0.2)) ÷ 0.15 ≈ −2.7:
unusually negative for this company. This describes tone; whether tone
predicts returns is a separate test.

## Background

- Tetlock, P. (2007). "Giving Content to Investor Sentiment: The Role of Media
  in the Stock Market." *Journal of Finance*, 62(3), 1139-1168.
- Baker, M. and Wurgler, J. (2006). "Investor Sentiment and the Cross-Section
  of Stock Returns." *Journal of Finance*, 61(4), 1645-1680.

These show associations in particular samples and periods. They are not
evidence that a given indicator works now.

## Common mistakes

- Comparing scores from different word lists or models.
- Using the position date of a lagged report as its availability date.
- Treating a high put-call ratio as pure fear when it may be hedging.
