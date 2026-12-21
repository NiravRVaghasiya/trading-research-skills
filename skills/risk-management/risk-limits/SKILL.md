---
name: risk-limits
description: Writes and checks a portfolio-level risk-limit policy chosen by the user - limits on position size, sector and asset exposure, gross and net exposure, leverage, volatility, VaR or expected shortfall, stress loss, drawdown, liquidity, concentration, correlation and counterparties - with each limit's measure, threshold, warning level, data source, check frequency and the response the user has defined for a breach; then checks the current portfolio against it and produces a breach report. Use when a user asks "set up risk limits", "am I within my limits?", "what should happen if drawdown hits 15%?", "create a risk policy" or "risk dashboard". Not for computing the underlying measures in depth (each has its own skill), choosing a risk appetite for someone (personal advice) or automatic trading on breaches.
license: MIT
metadata:
  version: "0.1.1"
---

# Portfolio Risk Limits

Produces two things: a **limit policy** (each limit with its measure,
threshold, warning level, frequency and breach response, all set by the
user) and a **limit check** (current values, status, breaches, data gaps).
No single risk policy suits everyone; the skill makes the user's choices
explicit, consistent and checkable.

**Never broken:** thresholds and breach responses are the user's. The skill
may show illustrative values to start from, labelled as such, and never
decides on the user's behalf. A breach report lists actions the policy
defines; it never places trades.

## When to use

- Writing a risk policy for a portfolio or strategy.
- Regular limit checks and dashboards.
- Reviewing a policy for gaps or inconsistent limits.

## When not to use

- Computing a measure in depth → its skill (for example `var-cvar-estimation`,
  `exposure-concentration`, `liquidity-risk`).
- Deciding how much risk a person should take → personal advice; outside
  the bundle.
- Automatic trading on breaches → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| The portfolio (holdings or returns) and valuation date | Stop and ask, for a check |
| The user's limits, or a request to draft a policy | Ask; drafts use the illustrative template in `references/limit-policy-template.md`, labelled |

### Optional

| Input | What it improves |
|---|---|
| Outputs of other risk skills (exposures, VaR, stress, liquidity) | Complete check |
| Previous check results | Trends and repeated breaches |
| Who approves exceptions | Governance section |

### Data requirements and alternatives

- **Code or spreadsheet:** a limit table with formulas for status.
- **No code:** a table filled by hand from the measures.
- Measures that cannot be computed are *Not checked*, never *Within limit*.
- **No file access:** the user pastes the policy and the current value of each
  measure.
- **No browsing:** not needed; every value comes from the user or from another
  skill's output.

## Workflow

1. **Draft or load the policy:** for each limit, the measure, how it is
   computed, threshold, warning level (default 80% of threshold), check
   frequency, data source and breach response
   (`references/limit-policy-template.md`).
2. **Check consistency:** limits that cannot all hold together (for example
   10 holdings each capped at 5% with full investment), or gaps (leverage
   allowed but no margin-distance limit).
3. **Gather current values** from the relevant skills or supplied numbers,
   each with date and label.
4. **Assign status:** within, warning, breach, *Not checked*.
5. **For breaches,** state the policy's response (reduce, review,
   document an exception) and the amount needed to return within limits.
6. **Track history:** repeated warnings and breaches.
7. **Report** the dashboard and data gaps.

**Stop and ask the user when:** the policy is missing a breach response for
a breached limit, or a limit's measure is undefined.

## Methods and decision criteria

| Status | Rule |
|---|---|
| Within | Value below warning level |
| Warning | Value between warning level and threshold |
| Breach | Value at or beyond threshold |
| Not checked | Measure unavailable, stale or not computed |

```text
Amount to reduce (position limit) = current value − threshold × capital
Utilisation = current value ÷ threshold
```

*Synthetic:* stress-loss limit 20% of capital; worst scenario loss 15.5%:
utilisation 78%, *Within* (warning at 16%).

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Distinguish **measured** values (from holdings) and **estimated** values
  (from models); model-based limits inherit model risk (`model-risk`).
- Historical volatility and correlation can change, especially in stress;
  volatility-based limits loosen in calm periods. Pair them with stress or
  notional limits.
- *Not checked* is shown as prominently as a breach.
- Exceptions are recorded with who approved them and until when.

## Output

1. **Summary:** breaches, warnings, not-checked items.
2. **Dashboard:** limit, measure, value, date, label, threshold,
   utilisation, status.
3. **Breaches:** amount to return within limits, policy response.
4. **Consistency findings.**
5. **History of warnings and breaches.**
6. **Policy document** (if drafted), with illustrative values marked.

## Limitations and failure conditions

- Limits based on estimates can be met while real risk is high.
- A complete policy cannot cover every risk; unlisted risks stay unmanaged.
- Stale inputs make the dashboard look calmer than reality.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `exposure-concentration`, `var-cvar-estimation`,
  `portfolio-stress-testing`, `drawdown-analysis`, `liquidity-risk`,
  `leverage-risk`, `counterparty-risk`, `model-risk`, `position-sizing`
