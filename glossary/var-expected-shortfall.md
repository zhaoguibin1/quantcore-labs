# Value at Risk (VaR) and Expected Shortfall (ES)

> VaR is the loss threshold that is exceeded only with a given small probability. Expected Shortfall is the average loss in that tail. Both are standard risk limits; ES is what Basel FRTB uses for market risk capital.
> URL: https://quantcore-labs.com/glossary/var-expected-shortfall/

Category: Risk Management. Term ID: `var-expected-shortfall`.

## Definition

Value at Risk at confidence level α is the loss that is not exceeded with probability α over a given horizon. Expected Shortfall (also called CVaR) is the average loss given that the loss exceeds VaR. ES therefore accounts for how bad the tail is, not only where it starts. Unlike VaR, it is a coherent risk measure (subadditive).

## Formula

```
VaR_α = −q_{1−α}(r)                         (q = quantile of returns)
ES_α  = −E[ r | r ≤ q_{1−α}(r) ]

Normal:          VaR = −(μ + σ·z),   ES = −(μ − σ·φ(z)/(1−α)),   z = Φ⁻¹(1−α)
Cornish-Fisher:  z_cf = z + (z²−1)S/6 + (z³−3z)K/24 − (2z³−5z)S²/36
                 (S = skewness, K = excess kurtosis)

Kupiec POF backtest (x exceptions in n days, p = 1−α, p̂ = x/n):
  LR = −2·ln[ (1−p)^{n−x} p^x / ((1−p̂)^{n−x} p̂^x) ]  ~ χ²(1)
```

## Institutional usage

- **Risk limits and reporting.** Daily 99% VaR is the classic desk limit. Basel FRTB replaced it with 97.5% ES for market-risk capital because ES captures tail severity.
- **Backtesting.** Regulators and risk teams count VaR exceptions and run the Kupiec test. Too many exceptions mean the model understates risk.
- **Strategy evaluation.** Historical VaR and ES of a backtest's daily returns are reported alongside Sharpe and max drawdown. The [performance calculator](https://quantcore-labs.com/tools/performance-analytics/) computes them from a pasted equity curve.

## Worked example by hand

Twenty daily returns, in percent: −3.1, 1.2, −0.4, 0.8, −1.8, 0.5, 1.5, −0.9, 0.2, −2.5, 1.1, −0.1, 0.7, −1.2, 1.9, 0.3, −0.6, 1, −0.2, 0.4. For a 90% confidence level the cut-off is the 10th percentile of returns.
- Sorted from the worst: −3.1, −2.5, −1.8, −1.2, ...
- numpy's linear-interpolation 10th percentile lies between the 2nd and 3rd worst observations: −1.870%. So **VaR(90%) = 1.870%** of the position.
- Expected Shortfall is the average of the returns at or below that cut-off, here the two worst days (−3.1% and −2.5%): **ES(90%) = 2.800%**.
Twenty points is a toy; the same arithmetic on 250 days at 99% rests on about two and a half observations.

## The three methods on one sample

500 synthetic daily returns, Student-t with 4 degrees of freedom scaled to 1.5% daily volatility (seed 20261202). The same sample through the page's three methods:
| Confidence | Method | VaR | ES |
| --- | --- | --- | --- |
| 97.5% | historical | 3.16% | 4.65% |
| 97.5% | normal | 3.07% | 3.67% |
| 97.5% | cornish-fisher | 3.52% | n/a |
| 99.0% | historical | 4.62% | 6.16% |
| 99.0% | normal | 3.65% | 4.18% |
| 99.0% | cornish-fisher | 4.98% | n/a |
The normal method understates the tail of fat-tailed returns, and the Cornish-Fisher quantile is unstable on a sample with a handful of extreme points, because the fourth moment of a t-distribution with 4 degrees of freedom does not exist and the sample kurtosis jumps between samples. With 500 points the 99% historical figures rest on five observations.

## Backtesting: the Kupiec test with few exceptions

A 99% one-day VaR over 250 trading days should be exceeded on about 2.5 days. The Kupiec proportion-of-failures test compares the observed count with that rate:
| Exceptions in 250 days | Expected | LR statistic | p-value | Verdict |
| --- | --- | --- | --- | --- |
| 1 | 2.5 | 1.18 | 0.278 | do not reject |
| 2 | 2.5 | 0.11 | 0.742 | do not reject |
| 4 | 2.5 | 0.77 | 0.380 | do not reject |
| 6 | 2.5 | 3.56 | 0.059 | do not reject |
| 9 | 2.5 | 10.23 | 0.001 | reject at 5% |
Six exceptions is more than twice the expected 2.5 yet is not enough to reject at the 5% level; nine is. A test with so few expected events has little power, so passing it is weak evidence that the model is right.

## What a one-day VaR misses when a stock can lock limit-down

A synthetic stock whose "efficient" price follows fat-tailed daily moves (Student-t, 4 degrees of freedom, 2.8% daily volatility, 400,000 days) but whose quoted price may move at most the daily limit per session and catches up on later days. For each limit: the 99% one-day historical VaR of the unconstrained and the limited price, how often the stock closes at limit-down, and what happens to a holder after the first limit-down close, assuming they cannot sell until a session does not close locked:
| Daily limit | 1-day VaR, unconstrained | 1-day VaR, limited | Days closing at limit-down | P(next close also limit-down) | Mean return from that close to the first unlocked close | 1st percentile of the same | Longest streak (days) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ±10% | 7.16% | 7.30% | 0.35% | 9% | −3.6% | −22.6% | 7 |
| ±20% | 7.16% | 7.18% | 0.02% | 6% | −6.9% | −36.1% | 3 |
The one-day VaR barely moves when the limit is applied (the limit trims the extreme day, and the catch-up moves land on the next day). The risk the number does not describe is the one in the last columns: from the first limit-down close until the first session that does not close locked (the earliest a conservative holder assumes they can sell), the stock keeps moving, and the left tail of that path return is far larger than the average. This depends on the catch-up mechanism assumed in the simulation (the quoted price chases the efficient price at the limit speed); it is a separate quantity from the one-day quantile, and the right way to size it is from your own history of locked episodes, not by scaling a one-day VaR.

## A-share notes

- **Daily limits.** ±10% on the main board, ±20% on ChiNext and STAR, ±30% on the Beijing exchange. Risk-warning ("ST") main-board stocks were ±5% until 3 July 2026 and have been ±10% since 6 July 2026 (any text that still says ±5% for ST stocks is out of date); ChiNext and STAR risk-warning stocks have always had the 20% limit. History that spans the change mixes two regimes.
- **T+1 and locked stocks.** A stock bought today cannot be sold until the next session, and a stock locked at limit-down may not be sellable at all, so the holding period over which VaR should be measured can be longer than one day.
- **New listings.** The first five sessions of a main-board, ChiNext or STAR listing have no daily limit; a VaR history that includes them has very different tails.
- **Index futures as a hedge.** Hedging a stock portfolio with index futures changes the VaR a lot, but basis risk and margin calls need their own treatment; they are not in a VaR on the stock leg alone.

## VaR and ES compared

| Measure | How it is computed | Strength | Weakness |
| --- | --- | --- | --- |
| VaR (historical) | a quantile of past returns | simple; no distribution assumption | ignores losses beyond the cut-off; needs many tail points |
| VaR (normal) | μ + zσ | fast; closed form | understates fat tails |
| VaR (Cornish-Fisher) | normal quantile with skew and kurtosis terms | adjusts for moments | unstable with few tail points; can overshoot |
| Expected shortfall (97.5%) | average loss beyond the cut-off | sees tail severity; subadditive | needs more data than VaR to estimate well |

## Pitfalls

- **Normal VaR understates fat tails.** On simulated Student-t (4 degrees of freedom) returns, 99% normal VaR is 3.26% against a historical 3.75%, and normal ES misses by even more (3.74% against 5.12%).
- **Cornish-Fisher can overshoot.** The expansion is only valid for moderate skew and kurtosis. On Student-t(4) samples scaled to 1% volatility the Cornish-Fisher 99% VaR is unstable: over five seeds with 2,000 observations it ranged from 3.75% to 13.12% (6.03% in one of them), against a true 99% quantile of 3.75%, because the fourth moment of a t-distribution with 4 degrees of freedom does not exist. Prefer historical or filtered-historical methods for heavy tails.
- **Sample size.** A 99% historical VaR from 250 days rests on about 2.5 observations. Use longer windows, or 97.5% ES, which averages more points.
- **√h scaling.** Multiplying 1-day VaR by √10 assumes i.i.d. returns. Volatility clustering and autocorrelation break it.
- **A-share price limits.** The ±10% daily limit (±20% on ChiNext and STAR, ±30% on the Beijing exchange; main-board risk-warning "ST" stocks were ±5% until 3 July 2026 and are ±10% since 6 July 2026) truncates observed daily losses. A stock that closes limit-down may stay locked, so the loss before a holder can sell can exceed what a 1-day historical VaR suggests; measure it from your own locked episodes.

## Python reference implementation

Requires numpy, scipy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/var-expected-shortfall/var-expected-shortfall.py

```python
import numpy as np
from scipy.stats import norm, chi2

def var_es(returns, alpha: float = 0.99, method: str = "historical") -> tuple:
    """One-period VaR and Expected Shortfall as positive loss fractions.
    method: "historical" | "normal" | "cornish-fisher" (skew/kurtosis-adjusted
    quantile; returns ES = nan because the expansion defines no tail mean)."""
    r = np.asarray(returns, dtype=float)
    r = r[~np.isnan(r)]
    if method == "historical":
        q = np.quantile(r, 1 - alpha)
        return -q, -r[r <= q].mean()
    mu, sd = r.mean(), r.std(ddof=1)
    z = norm.ppf(1 - alpha)
    if method == "normal":
        return -(mu + sd * z), -(mu - sd * norm.pdf(z) / (1 - alpha))
    if method == "cornish-fisher":
        # VaR only: CF adjusts the quantile, it does not define a tail mean.
        x = (r - mu) / sd
        s, k = np.mean(x ** 3), np.mean(x ** 4) - 3
        zc = z + (z**2 - 1) * s / 6 + (z**3 - 3*z) * k / 24 - (2*z**3 - 5*z) * s**2 / 36
        return -(mu + sd * zc), float("nan")
    raise ValueError(method)

def kupiec_pof(returns, var_series, alpha: float = 0.99) -> dict:
    """Kupiec proportion-of-failures backtest. var_series: forecast VaR (positive)
    made BEFORE each return. H0: exception rate = 1 - alpha."""
    r, v = np.asarray(returns, float), np.asarray(var_series, float)
    n, x, p = len(r), int((r < -v).sum()), 1 - alpha
    ph = x / n
    ll0 = (n - x) * np.log(1 - p) + x * np.log(p)
    ll1 = (0.0 if x == n else (n - x) * np.log(1 - ph)) + (0.0 if x == 0 else x * np.log(ph))
    lr = -2 * (ll0 - ll1)
    return {"n": n, "exceptions": x, "expected": n * p, "lr": lr, "pvalue": 1 - chi2.cdf(lr, 1)}
```

## FAQ

**Should I use 95%, 99% or 97.5%?**

99% one-day VaR is the traditional trading-desk limit and Basel VaR standard; 97.5% ES is the Basel FRTB standard and is roughly comparable in level to 99% VaR under normality while being more stable to estimate. 95% is common for strategy reporting because it has more tail observations.

**Why is Expected Shortfall preferred to VaR?**

VaR says nothing about losses beyond the threshold and is not subadditive, so combining two portfolios can show higher VaR than the sum of their VaRs. ES averages the whole tail and is coherent, which makes it better for limits and capital allocation.

**Is 99% VaR the same as 97.5% expected shortfall?**

Under a normal distribution they are almost equal, which is why Basel's market-risk framework moved from 99% VaR to 97.5% ES without changing the capital level much on normal data. With fat tails ES is larger. The two measure different things: a quantile versus an average beyond it.

**How should price limits change a VaR calculation for A-shares?**

Treat the one-day VaR and the loss while locked as separate numbers. In the simulation above the one-day VaR hardly changed when the ±10% limit was applied, but the return from the first limit-down close to the first unlocked close had a 1st percentile of about −23% on a ±10% board, a tail the one-day quantile does not describe.

**What are the current daily limits for risk-warning (ST) stocks?**

Since 6 July 2026, main-board risk-warning stocks have the same ±10% daily limit as other main-board stocks; before that it was ±5%. ChiNext and STAR risk-warning stocks have been ±20%.

## Use it in a calculator

- [Performance & Drawdown Analytics](https://quantcore-labs.com/tools/performance-analytics/)
- [Monte Carlo Asset Simulator](https://quantcore-labs.com/tools/monte-carlo-asset-sim/)

## Related

- [Information Coefficient (IC)](https://quantcore-labs.com/glossary/information-coefficient/)
- [Vectorised Daily Backtest with A-share Trading Constraints](https://quantcore-labs.com/code/vectorized-backtest/)

