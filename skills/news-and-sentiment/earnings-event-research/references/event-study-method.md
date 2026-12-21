# Event-study method

| Field | Value |
|---|---|
| Scope | Abnormal returns, event windows, surprise measures and implied moves |
| Used by | `earnings-event-research` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Timing

| Announcement time | Day 0 |
|---|---|
| Before the market opens | That day |
| During trading hours | That day (intraday analysis may use the exact time) |
| After the close | Next trading day |
| Unknown | Show both days; mark *Uncertain* |

Use the exchange's trading calendar; weekends and holidays move day 0.

## Windows

| Window | Use |
|---|---|
| Estimation: days −250 to −30 | Fit the market model; ends well before the event |
| Event: day −1 to day +1 | Captures leaks and late reactions |
| Post-event: day +2 to day +60 | Drift, descriptive only for one event |

## Expected-return models

| Model | Expected return | Note |
|---|---|---|
| Market-adjusted | R_market | No estimation; fine for short windows |
| Market model | α + β × R_market | Standard default |
| Factor model | Several factors | Needs factor data; `factor-exposure-analysis` |

## Worked example (*Synthetic*)

Market model from the estimation window: α = 0.0002, β = 1.2, standard
deviation of daily abnormal returns 1.5%.

| Day | Stock | Market | Expected | AR |
|---|---|---|---|---|
| −1 | +0.5% | +0.3% | +0.38% | +0.12% |
| 0 | −6.0% | −1.0% | −1.18% | −4.82% |
| +1 | −1.0% | +0.2% | +0.26% | −1.26% |

CAR[−1, +1] = 0.12 − 4.82 − 1.26 = −5.96%. Day 0 |AR| 4.82% > 2 × 1.5%: a large
reaction. Standard error of a 3-day CAR ≈ 1.5% × √3 ≈ 2.6%, so t ≈ −2.3. With
one event this is a description, not a pattern.

## Surprise measures

```text
Surprise %  = (actual − consensus) ÷ |consensus|
Standardised unexpected earnings (SUE) = (actual − expected) ÷ s.d. of past surprises
```

Percentage surprises explode when consensus is near zero; use SUE or the
absolute surprise then.

## Implied move

The price of an at-the-money straddle (a call plus a put at the same strike)
is roughly the expected absolute move to expiry under the option model.
Dividing by the share price gives the move as a percentage. Use the expiry
just after the event and note that it includes ordinary days too.

## Many events

- Average AR by day and cumulative average (CAAR); test with cross-sectional
  standard errors.
- Events clustered on the same dates are correlated; standard errors that
  assume independence are too small.
- Use a point-in-time universe including delisted companies.

## Background

- MacKinlay, A. C. (1997). "Event Studies in Economics and Finance."
  *Journal of Economic Literature*, 35(1), 13-39.

## Common mistakes

- Day 0 on the announcement date for an after-close release.
- Estimation window that includes the event.
- Calling one event's CAR "the market's verdict".
