# Theoretical Model Summary: Herkenhoff, Phillips & Cohen-Cole (2016)

> **Paper:** "How Credit Constraints Impact Job Finding Rates, Sorting & Aggregate Output"
> **Source:** NBER Working Paper No. 22274 (May 2016)

---

## Overview

The paper develops a **general equilibrium labor sorting model with consumer credit** — the first of its kind. The model is used to (1) structurally estimate the elasticity of unemployment duration and re-employment earnings with respect to credit access, and (2) simulate how tightening household borrowing limits during a recession affects output, productivity, and worker-firm sorting.

---

## Agents

The economy has three types of agents:

| Agent | Risk Attitude | Role |
|---|---|---|
| Households | Risk averse, finite-lived | Work, search for jobs, save/borrow, potentially default |
| Entrepreneurs | Risk neutral | Invest in capital, post vacancies, match with workers |
| Lenders | Risk neutral | Provide credit to households and firms at the risk-free rate |

---

## Household Heterogeneity

Households differ along five dimensions:

- **Employment status** `e ∈ {Employed (W), Unemployed (U)}`
- **Net asset position** `b ∈ [b̲, b̄]` — positive = saving, negative = borrowing
- **Human capital** `h ∈ [h̲, h̄]` — accumulated while employed, depreciates during unemployment
- **Firm capital of current match** `k ∈ [k̲, k̄]`
- **Credit standing** `a ∈ {Good (G), Bad (B)}` — bankruptcy excludes households from asset markets

### Human Capital Dynamics

Human capital evolves stochastically:
- **While employed:** increases by `Δ` with probability `p⁺`
- **While unemployed:** decreases by `Δ` with probability `p⁻`

This generates realistic long-run earnings losses from displacement and creates incentives for workers to find high-capital jobs quickly.

---

## Labor Market: Directed Search

The labor market follows the **directed search** framework of Menzio & Shi (2010, 2011), with separate submarkets indexed by firm capital level `k`.

- Unemployed workers **choose which submarket to enter** — i.e., which type of firm (by capital intensity) to target.
- A matching function `M(u, v)` determines job-finding rates `p(θ)` and firm hiring rates `p_f(θ)` as functions of market tightness `θ = v/u`.
- Workers with more liquid resources (savings or credit) can afford to wait and search in **higher-capital submarkets**, leading to better matches.

---

## Production

Firms produce output using a **Cobb-Douglas, supermodular** production function:

```
f(y, h, k) = y · h^a · k^(1−a)
```

- `y` = aggregate total factor productivity (TFP)
- `h` = worker human capital
- `k` = firm physical (or intellectual) capital
- Supermodularity means **high-`h` workers are more productive at high-`k` firms**, creating incentives for positive assortative matching.

Output is split: workers receive share `α`, firms keep `1 − α` minus a fixed operating cost `fc`.

---

## Firm Problem

Entrepreneurs borrow to finance capital investment before finding a worker. The key features:

- Firms face a **financing constraint** when initially posting a vacancy (they must borrow `b_f < 0` to fund capital `k`).
- If no worker is found, the firm defaults and capital is lost.
- Once matched, firms repay their loan immediately from cash flow.
- **Free entry** pins down market tightness in each submarket:

```
θ(h, k; Ω) = p_f⁻¹ [ (κ + (1 + r_f)k) / J(h, k) ]
```

where `κ` is the vacancy posting cost and `J(h, k)` is the firm's value from a match.

---

## Credit and Default

### Household Borrowing
- Households in **good standing** can freely save or borrow up to an exogenous limit `b̲`.
- Debt is **individually priced**: lenders break even at the risk-free rate, so riskier borrowers face higher interest rates (and many hit an "effective limit" before the formal one).

### Default (Bankruptcy)
- Households with negative asset positions `b < 0` can choose to default each period.
- Default punishment mirrors **U.S. Chapter 7 bankruptcy**: exclusion from asset markets, utility penalty `χ`.
- With probability `λ`, a bankrupt household regains market access (calibrated to ~7-year statutory exclusion).

---

## Aggregate State

The aggregate state `Ω = (y, b, μ)` consists of:
- `y`: TFP (follows an AR(1) process)
- `b`: economy-wide borrowing limit (can tighten exogenously)
- `μ`: distribution of agents across all individual states

### Block Recursive Equilibrium
The model admits a **Block Recursive Equilibrium** (following Shi 2009; Menzio & Shi 2011), meaning household policy functions and prices **do not depend on the full distribution `μ`** — only on `(y, b)`. This makes the model tractable to solve and simulate.

---

## Equilibrium Conditions

An equilibrium consists of:

1. **Optimal household decisions** — saving/borrowing, default, and submarket choice, given prices and market tightness.
2. **Free entry in the labor market** — firms post vacancies until expected profits equal entry costs.
3. **Zero-profit lending** — bond prices for both households and firms satisfy break-even conditions.
4. **Consistent aggregate law of motion** — distribution `μ` evolves according to household policy functions.

---

## Key Mechanism: Credit → Search → Sorting → Output

```
More credit access
       ↓
Households can self-insure during unemployment
       ↓
Workers search in higher-capital submarkets (better jobs)
       ↓
Better worker-firm sorting → higher productivity & output
       ↑
[Converse: tighter limits → constrained workers rush to low-capital jobs]
```

When borrowing limits **tighten** during a recession:
- Low-asset workers lose self-insurance ability → accept low-capital jobs quickly
- **Employment recovers faster** (more people take any available job)
- But **labor productivity and output remain depressed** (jobs are lower quality)
- Standard sorting measures (h-k correlation) paradoxically *improve* — because low-h workers are forced into low-k jobs, increasing the measured correlation even as aggregate output falls

---

## Calibration Targets (Stochastic Steady State, 1970–2007)

| Moment | Model | Data | Key Parameter |
|---|---|---|---|
| Unemployment rate | 8.93% | 8.90% (U6) | Entry cost `κ` |
| Consumption drop 1yr after layoff | 84.6% | 84% | UI benefit `z` |
| Consumption drop 2yrs after layoff | 97.1% | 97% | HC depreciation `p⁻` |
| Income growth rate (age 25) | 1.08%/qtr | 1.05%/qtr | HC appreciation `p⁺` |
| Fraction HHs with liquid assets < 1% of income | 9.3% | 25.4% | Discount factor `β` |
| Volatility of unemployment / productivity | 2.69 | 9.5 | Fixed cost `fc` |
| Autocorrelation of unemployment | 0.73 | 0.94 | Leisure flow `η` |
| Bankruptcy rate | 0.01%/qtr | 0.10%/qtr | Penalty `χ` |

Duration and earnings elasticities with respect to credit are **not targeted** — they are used as out-of-sample validation.

---

## Non-Targeted Validation

The model successfully replicates the empirically estimated elasticities without being calibrated to them:

| Moment | Model | OLS | IV (GS) | IV (Saiz) |
|---|---|---|---|---|
| Duration elasticity (10% more credit → weeks longer unemployed) | 0.61 | 0.25 | 0.51 | 1.51 |
| Replacement rate elasticity (job finders only) | 0.18 | 0.033 | 0.085 | 0.172 |
| Replacement elasticity (incl. zeros) | −0.024 | −0.005 | 0.017 | −0.129 |

---

## Main Counterfactual: Tightening Debt Limits (2007–2009)

The model is used to simulate the 2007–2009 recession by feeding in actual TFP residuals, then permanently tightening the borrowing limit in 2008-Q4.

**Results (tight vs. constant debt limit economy):**

| Outcome | Effect of Tighter Limits |
|---|---|
| Employment | ↑ Recovers faster |
| Labor productivity | ↓ −0.28 pp, persistent |
| Aggregate output | ↓ −0.11 pp |
| Aggregate firm capital | ↓ Slower recovery by ~6 quarters |
| Sorting (h-k correlation) | ↑ Improves — but misleadingly |

This reveals a **speed-health tradeoff**: tighter credit makes the employment recovery look better while masking deeper damage to productive capacity.

---

## Limitations and Extensions

- On-the-job search is excluded for tractability.
- Baseline model assumes static firm capital (relaxed in the appendix with dynamic investment — results are robust).
- Firm credit constraints are not modeled (noted as future work).
- The model uses directed search with fixed wage shares (`α`), abstracting from bargaining.

---

*Summary prepared from NBER Working Paper No. 22274.*
