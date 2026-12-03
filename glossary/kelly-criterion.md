# Kelly Criterion

> The bet size that maximises expected logarithmic growth. For a binary bet it is an exact fraction of wealth. For a continuous return it is approximately mean over variance. It is a sizing formula, not advice to use it.
> URL: https://quantcore-labs.com/glossary/kelly-criterion/

Category: Position Sizing. Term ID: `kelly-criterion`.

## Definition

A log-utility investor who can repeat the same bet wants the fraction of wealth that maximises the expected log of wealth after the bet. For a binary outcome that pays net odds b with probability p, that fraction is p − (1 − p) / b. For a continuous excess return with mean μ and variance σ², the corresponding unconstrained fraction is approximately μ / σ² when the higher moments are ignored. Estimated μ and σ² are noisy, and the full fraction is aggressive when the estimate is wrong, so practitioners who use the idea often scale it down. Nothing on this page says that an investor should.

## Formula

```
Binary bet, win probability p, net odds b (win b for each 1 staked):
  f* = p − (1 − p) / b = (b p − (1 − p)) / b

Continuous approximation, excess mean μ and variance σ² over the same horizon:
  f* ≈ μ / σ²

f* < 0 means the edge is negative: the formula says stake nothing on that side.
f* > 1 means the approximation wants leverage. The binary formula assumes you cannot stake more than wealth if you cap it; this function does not cap.
```

## What the two formulas assume

- The binary formula is exact for one repeated i.i.d. bet with known p and b, and for an objective that only cares about expected log wealth. Change the objective and the fraction changes.
- The continuous formula is a small-bet or diffusion approximation. It ignores skew and the chance of a loss large enough to make the log argument non-positive. A return distribution with a fat left tail is exactly where that matters.
- Volatility in the denominator is the same object as in the [Sharpe ratio](https://quantcore-labs.com/glossary/sharpe-ratio/), but the Kelly fraction is not a Sharpe ratio. Sharpe divides by standard deviation and annualises. Kelly divides by variance and is a weight.

## Worked example

A bet that pays even money (b = 1, win 1 for each 1 staked) and wins with probability p = 0.55.
- f* = p − (1 − p)/b = 0.55 − 0.45/1 = **0.10**, so stake 10% of wealth.
- Expected log growth per bet at fraction f is g(f) = p·ln(1 + b·f) + (1 − p)·ln(1 − f). At f* it is 0.501% per bet.
| Stake | Fraction of wealth | Expected log growth per bet | Share of the full-Kelly growth |
| --- | --- | --- | --- |
| 0.25× Kelly | 2.5% | 0.219% | 44% |
| 0.5× Kelly | 5.0% | 0.375% | 75% |
| 1× Kelly | 10.0% | 0.501% | 100% |
| 1.5× Kelly | 15.0% | 0.374% | 75% |
| 2× Kelly | 20.0% | −0.014% | −3% |
Half Kelly keeps 75% of the growth rate, and twice Kelly (20% of wealth) earns −0.014%, slightly below zero, which means no growth at all: growth is the same at 0.5× and 1.5×, but any fraction below 1× stays positive while staking twice the optimum or more does not. That asymmetry is the usual argument for staking less than the estimate, not a rule.

## When the edge is overestimated

The inputs are estimates. Suppose the stake was sized for p = 0.55 (10% of wealth) but the true win probability is lower:
| True p | Log growth per bet at the 10% stake | Log growth per bet at half of it (5%) |
| --- | --- | --- |
| 0.55 | +0.501% | +0.375% |
| 0.53 | +0.099% | +0.175% |
| 0.52 | −0.101% | +0.075% |
| 0.51 | −0.302% | −0.025% |
| 0.50 | −0.503% | −0.125% |
At p = 0.52 the full stake already has negative expected log growth, while the half stake is still positive. A 3-point error in p is easily inside the sampling noise of a few hundred observed bets.

## The continuous version on an A-share-style series

A synthetic A-share-like daily return stream: annual mean 10%, annual volatility 35%, fat-tailed (Student-t, 4 degrees of freedom), clipped at the ±10% daily price limit, 242 days a year. Over 2 million simulated days the continuous formula μ/σ² gives **f* ≈ 0.88** (μ = 10.0%, σ² = 0.1140 per year).
Now estimate f* the way a researcher would, from one year of daily data, 3,000 times:
| Percentile of estimated f* (1 year of data) | 5th | 25th | 50th | 75th | 95th |
| --- | --- | --- | --- | --- | --- |
| Estimated μ/σ² | −4.02 | −1.18 | 0.86 | 2.87 | 6.02 |
The sampling error of an annual mean at 35% volatility is about 35 percentage points a year, so the estimate swings between roughly −4.0 and 6.0 on identical true dynamics. Expected log growth of fixed fractions on the long simulated stream, per year:
| Fraction of wealth invested | Expected log growth per year |
| --- | --- |
| 0.25 | 2.2% |
| 0.50 | 3.6% |
| 0.88 | 4.4% |
| 1.00 | 4.3% |
| 1.50 | 2.2% |

## A-share notes: T+1 and price limits

Two A-share rules matter for a Kelly-style weight.
- **The stake is not a freely adjustable dial.** Stocks are T+1: a position bought today cannot be reduced until the next trading day, and a stock locked at its limit-down price may not be sellable at all. A plan to "cut to half Kelly if the edge fades" assumes liquidity the market may not give you that day.
- **The limit caps one day, not the path.** A main-board stock (±10%, risk-warning "ST" stocks included since 6 July 2026) can fall at most 10% in a session, but consecutive limit-down days compound. Loss on the position after n locked limit-down days is 1 − 0.9^n:
| Locked limit-down days | Price loss | Wealth loss at a 50% weight | Wealth loss at a 100% weight |
| --- | --- | --- | --- |
| 1 | 10.0% | 5.0% | 10.0% |
| 2 | 19.0% | 9.5% | 19.0% |
| 3 | 27.1% | 13.5% | 27.1% |
With f·loss near 1 the log-growth objective diverges (wealth near zero), so a weight near 100% in a stock that can lock down is outside what the formula can guide. A negative estimate cannot be acted on by most investors either, which is the last point below. ChiNext and STAR stocks have ±20% limits, so three locked days is 1 − 0.8³ = 48.8%. Retail short selling is also largely unavailable (securities lending via the refinancing channel has been suspended since 11 July 2024 and the margin requirement for short sales is 100%), so negative f* in these markets usually means "hold none", not "short".

## Versions of the formula

| Version | Inputs | When it is exact or reasonable | What it leaves out |
| --- | --- | --- | --- |
| Binary formula | p, b (net odds) | exact for one repeated i.i.d. bet and log utility | ignores fees, ruin constraints, estimate error |
| Continuous μ/σ² | excess mean, variance | small-bet / diffusion approximation | ignores skew and fat left tails; clipped returns change the answer |
| Fractional Kelly | scale of 0.25 to 0.5 | ad-hoc shrink for estimate error | convention, not a theorem |

## Pitfalls

- **The inputs are estimates.** Full Kelly computed from a sample mean is famous for suggesting large weights that were an artefact of the sample. A fraction of the estimate (half Kelly, quarter Kelly) is a common ad-hoc shrink. This code does not apply one.
- **No drawdown constraint.** Log growth can coexist with deep [drawdowns](https://quantcore-labs.com/glossary/max-drawdown/). The formula does not know your limit.
- **Odds b are net odds.** Even money is b = 1, not 2. Passing the decimal payout (2.0 for even money) instead of the net profit (1.0) counts the stake as profit, overstates the odds and inflates f*: with p = 0.55, f* = (bp − q)/b is 0.10 at b = 1 but 0.325 at b = 2.
- **Not a recommendation.** The function returns a number from an objective. It does not say the bet is worth making.

## Python reference implementation

Requires standard library. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/kelly-criterion/kelly-criterion.py

```python
def kelly_fraction(p, b) -> float:
    """Fraction of wealth for a binary bet. p = win probability, b = net odds.

    f* = p - (1 - p) / b. Does not cap at 0 or 1. Not a recommendation to bet.
    """
    p, b = float(p), float(b)
    if not 0.0 <= p <= 1.0:
        raise ValueError("p must be in [0, 1]")
    if b <= 0:
        raise ValueError("b, the net odds, must be positive")
    return p - (1.0 - p) / b

def kelly_continuous(mu, variance) -> float:
    """Approximate Kelly fraction mu / variance for a continuous excess return.

    Ignores higher moments. Not a position-sizing recommendation.
    """
    mu, variance = float(mu), float(variance)
    if variance <= 0:
        raise ValueError("variance must be positive")
    return mu / variance
```

## FAQ

**Why do people use half Kelly?**

Because p, b, μ and σ² plugged into the formula are estimates, and the expected log growth falls off slowly just below the optimum and steeply above it. Betting less than the estimated full fraction gives up a little growth on the estimated edge and hurts less when the edge was overstated. Half is a convention, not a theorem, and this page does not apply it.

**What does a negative fraction mean?**

For the binary bet, the probability and the odds do not compensate each other: expected log wealth is higher at a stake of zero than at a long stake. It is not an instruction to take the other side unless that side is a bet you can actually price with its own p and b.

**What happens if I put decimal odds into the binary formula?**

It overstates the fraction. The formula wants net odds b (the profit per unit staked), so even money is b = 1. Passing the decimal payout 2.0 instead of 1.0 makes f* larger: for p = 0.55 the fraction goes from 0.10 to 0.325, more than three times the optimum.

**Why is the continuous Kelly estimate so unstable?**

Because the mean return is hard to measure. In the simulation above, one year of daily data produced estimates from about −4.0 to 6.0 for a process whose true value is 0.88.

## Related

- [Sharpe Ratio](https://quantcore-labs.com/glossary/sharpe-ratio/)
- [Maximum Drawdown](https://quantcore-labs.com/glossary/max-drawdown/)

