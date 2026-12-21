---
name: counterparty-risk
description: Assesses counterparty risk - the risk of loss if a broker, custodian, bank, exchange, clearing member, derivatives dealer, fund platform or issuer of a structured product fails or cannot pay - by listing each counterparty, the assets and exposures held with or owed by it, the legal protections the user can document (segregation, client-money rules, investor-protection schemes, collateral and netting agreements), concentration across counterparties and the evidence available on their condition. Use when a user asks "what happens if my broker fails?", "how much do I have with each bank or platform?", "am I protected?", "what is my exposure to this swap dealer?" or "should I spread assets across custodians?". Not for an issuer's own credit analysis (leverage-liquidity-analysis), market-wide credit conditions (credit-liquidity-conditions) or legal advice.
license: MIT
metadata:
  version: "0.1.1"
---

# Counterparty Risk

Produces a **counterparty map**: each party the user depends on, what is
held with or owed by it, what documented protections apply, how
concentrated the exposure is, and what is unknown. Counterparty failures
are rare but can freeze or lose assets that look perfectly safe in a
portfolio report.

**Never broken:** protections (segregation, compensation schemes, their
limits) are stated only from documents the user provides or the assistant
retrieves and cites, for the user's jurisdiction. The skill does not give
legal advice and says so when a question needs it.

## When to use

- Listing where assets are held and what is owed by whom.
- Checking concentration across brokers, banks and platforms.
- Reviewing derivative, lending or structured-product exposures.

## When not to use

- Credit analysis of a company → `leverage-liquidity-analysis`.
- Market-wide credit stress → `credit-liquidity-conditions`.
- Legal interpretation of agreements → a qualified professional.

## Inputs

### Required

| Input | If missing |
|---|---|
| List of accounts and counterparties with assets and amounts | Stop and ask |
| Jurisdiction of each account | Ask; protections cannot be described without it |

### Optional

| Input | What it improves |
|---|---|
| Account agreements, custody terms, compensation-scheme documents | Protections |
| Derivative positions with mark-to-market and collateral | Net exposure |
| Securities lending or rehypothecation terms | Hidden exposure |
| Public information on the counterparty (ratings, filings), dated | Condition |

### Data requirements and alternatives

- **No browsing:** protections only from supplied documents; otherwise
  *Unknown, check with the provider or regulator*.
- **No code:** a counterparty table is a simple list.
- **No file access:** the user pastes the relevant terms (custody, margin,
  account protection) and the list of providers.

## Workflow

1. **List counterparties:** broker, custodian, bank, platform, exchange or
   clearing house, dealer, product issuer.
2. **Record exposure:** assets held (securities, cash), amounts owed
   (derivative gains, receivables), collateral posted.
3. **Classify the asset type** at each: client securities (often held
   separately from the firm's own assets), client cash (rules differ),
   unsecured claims (structured notes, deposits above scheme limits).
4. **Document protections** from supplied or cited sources: segregation,
   compensation scheme and its limit, netting and collateral agreements.
5. **Net exposure** for derivatives: mark-to-market owed to the user minus
   collateral held for the user.
6. **Concentration:** share of total assets and of unprotected exposure per
   counterparty.
7. **Condition evidence:** any dated public information, labelled; no
   prediction of failure.
8. **Report** with unknowns and options (for example spreading assets) as
   options.

**Stop and ask the user when:** jurisdiction is unknown, or the user wants a
legal conclusion about recovery in a failure.

## Methods and decision criteria

| Exposure type | Typical treatment (check the documents) |
|---|---|
| Segregated client securities | Usually returned to clients in a failure, after delays |
| Client cash | Depends on client-money rules; may become an unsecured claim |
| Deposits | Covered by deposit insurance up to a limit, where it exists |
| Structured notes | Unsecured claim on the issuer |
| Derivative gains not collateralised | Unsecured claim on the dealer |

```text
Unprotected exposure = assets and claims not covered by documented segregation or schemes
Derivative net exposure = max(0, mark-to-market owed to user − collateral held for user)
```

| Reading | Rule (default, illustrative) | User can change? |
|---|---|---|
| Concentrated | More than 50% of assets, or any unprotected exposure above 10%, with one counterparty | Yes |
| Documentation gap | Protection claimed but no document | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Protection descriptions name the document and jurisdiction; scheme
  limits are stated with their date because they change.
- Failure recovery takes time even when assets are protected; access delay
  is a risk.
- Ratings and public data are dated and labelled; no failure forecast.

## Output

1. **Summary:** largest and least protected exposures.
2. **Counterparty table:** party, role, assets, claims, protections
   (documented or unknown), unprotected amount.
3. **Derivative net exposures.**
4. **Concentration.**
5. **Condition evidence,** dated.
6. **Unknowns, options, limitations;** note that this is not legal advice.

## Limitations and failure conditions

- Real outcomes of a failure depend on law, records and administrators.
- Hidden exposures (lending of client securities, omnibus accounts) may not
  be visible to the user.
- Information on a counterparty's condition is often late.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `leverage-risk`, `liquidity-risk`, `credit-liquidity-conditions`,
  `exposure-concentration`, `risk-limits`
