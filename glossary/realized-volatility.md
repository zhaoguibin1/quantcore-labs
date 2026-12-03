# Realized Volatility

> The square root of the sum of squared log returns inside one window, optionally scaled to a year. For a single day of intraday prices, multiplying by 252 annualises that day's realized variance. Do not do that to a stack of many days.
> URL: https://quantcore-labs.com/glossary/realized-volatility/

Category: Volatility Modeling. Term ID: `realized-volatility`.

## Definition

Realized variance over a window is the sum of squared logarithmic returns of the prices inside it. Realized volatility is its square root. Under a diffusion with no jumps, that sum estimates the integrated variance of the window, and finer sampling makes the estimate tighter until microstructure noise dominates. The function annualises by multiplying the sum by a periods-per-year factor before the square root. That factor is correct when the sum is one period's variance (one day, if the factor is 252). Applied to a year of already-daily returns it multiplies a yearly total by 252 and overstates volatility by about sqrt(252).

## Formula

```
r_i = ln(P_i / P_{i−1})
RV  = sqrt( (Σ_i r_i²) · P )

P = periods per year used to annualise THIS window.
One day of intraday returns → P = 252 (or 242) gives an annualised number from that day.
A window you do not want to annualise → P = 1, which returns sqrt(Σ r_i²).

The sum of squares, not the square of the sum. Signs of returns do not matter.
```

## What the window is

- Pass the prices of one period. A session of one-minute prices in, an annualised volatility for that session out, if you set the factor to the number of sessions in a year.
- To describe a year, compute each day's sum of squares and then average the daily realized variances, and only then scale. This function does not do that average. It scales whatever sum you hand it.
- Close-to-close volatility is the ordinary standard deviation of daily log returns, a different estimator. Range estimators such as [Parkinson](https://quantcore-labs.com/glossary/parkinson-volatility/) use high and low. A conditional model is [GARCH](https://quantcore-labs.com/glossary/garch/).

## Worked example: five returns to an annualised number

Six closes, five log returns. The table lists ri = ln(Pi/Pi−1) and ri² in units of 10⁻⁴:
| # | Move | Log return | r² (×10⁻⁴) |
| --- | --- | --- | --- |
| 1 | 100.0 → 101.0 | 0.9950% | 0.9901 |
| 2 | 101.0 → 99.5 | −1.4963% | 2.2389 |
| 3 | 99.5 → 100.5 | 1.0000% | 1.0000 |
| 4 | 100.5 → 102.0 | 1.4815% | 2.1949 |
| 5 | 102.0 → 101.0 | −0.9852% | 0.9707 |
Σr² = 7.3945 × 10⁻⁴, so the mean daily variance is 1.4789 × 10⁻⁴ and the daily volatility is 1.2161%. Annualised over 252 days, 19.31%. In the page's function that is `realized_vol(prices, periods_per_year=252/5)` = 19.31%, *not* `realized_vol(prices, 252)`, which returns 43.17%: the argument scales the *sum* of squares, so a window of N returns needs 252/N.

## The annualisation pitfall for multi-day windows

The same effect on 20 synthetic daily returns (Gaussian, 1.2% daily volatility, seed 20261202):
| Call | Result | Comment |
| --- | --- | --- |
| realized_vol(prices, 252) | 90.1% | overstated: sums 20 days of variance and labels it one year's |
| realized_vol(prices, 252/20) | 20.1% | correct: annualised mean daily variance |
| np.std(r, ddof=1) * sqrt(252) | 19.9% | close; subtracts the sample mean and uses N−1 |
| realized_vol(prices, 1) | 5.7% | raw 20-day volatility, not annualised |
Ratio of the first two lines: 4.47 = √20.

## Sampling frequency and quote noise

An efficient price with 25% annualised volatility sampled each minute of a 240-minute A-share session (09:30–11:30 and 13:00–15:00), 250 days, and the same path observed with an independent ±0.02% bid-ask bounce on every quote (seed 20261202). Realised volatility from squared returns at different sampling intervals, annualised with 242 days:
| Sampling interval | From the efficient price | From quotes with bid-ask bounce |
| --- | --- | --- |
| 1-minute | 25.1% | 26.0% |
| 5-minute | 25.3% | 25.4% |
| 15-minute | 25.6% | 25.6% |
| 30-minute | 25.5% | 25.5% |
| 60-minute | 25.8% | 25.7% |
| close to close within the day | 27.8% | 27.8% |
Both columns sit near 25% (the simulated path's own realised value is a little different from 25% because the sample is finite). The bounce shows up in the 1-minute row only, where it adds about a point; every return carries two copies of the noise, so the bias scales with the spread and shrinks as the interval grows. With a wider spread or tick-by-tick sampling it is much larger, which is why practitioners use 5-minute or 15-minute sampling, subsampling or noise-robust estimators. The size of the bias depends entirely on the assumed spread; check it on your own quotes.

## Overnight returns

Intraday-only realised volatility leaves out the close-to-open gap. If a share of the daily variance arrives overnight, an intraday-only estimate understates the total. With an assumed overnight share of 25%, the intraday estimate shows 86.6% of the close-to-close volatility (√0.75), i.e. 13.4% too low; with 40% it shows 77.5%. Measure the overnight share on your own data; it differs by stock and period.

## From realised volatility to a variance contract

The variance a futures or swap contract settles on is the annualised *mean of squared returns, with the mean return assumed to be zero*, which is the page's quantity squared. Cboe's S&P 500 Variance (VA) futures, launched on 23 September 2024, settle on 252 times the average squared daily log return, quoted in percentage points squared (return × 100), with a $1 multiplier per variance point. For the five returns above that is 252/5 × Σ(100 r)² = 372.7 variance points, a volatility of √372.7 = 19.31%.
Suppose a long position was opened at a variance of 400 (a 20% volatility strike). A settlement at 372.7 would pay −27.3 dollars per contract, and a settlement of 625 (25% volatility) would pay +225 dollars; at 15% volatility it would pay −175 dollars. The payoff is linear in variance and therefore convex in volatility: the gain from a 5-point rise in volatility (from 20 to 25) is $225, and the loss from a 5-point fall (20 to 15) is $175.
The settlement details (day count, which fixing is used for the last return, rounding, the first return) are set by the contract specification; check the exchange's current document before relying on any of this.

## A-share notes

- **No variance futures.** As of 2 December 2026, CFFEX lists index futures (IH, IF, IC, IM) and index options (HO, IO, MO). The recent listing notices (for example 2026 No. 40, 46 and 53) cover only those; I found no exchange-listed variance or volatility futures on A-share indices. A realised-variance exposure therefore has to be built from options or traded over the counter.
- **Trading day.** 240 minutes in two sessions. Use the exchange calendar to count days (about 242 sessions a year) rather than 252.
- **Limits.** The ±10% main-board limit caps a single day's log return at ln(1.10) = 9.53% (or ln(0.90) = −10.54%), so a single locked day contributes at most 91×10⁻⁴ to Σr². Locked days also make returns arrive in lumps over several sessions, which makes daily realised volatility understate the true variance of the price you could not trade.
- **Call auctions.** The opening auction sets the first price; the closing auction price is the day's close. Mixing auction prints with continuous-trading quotes changes the first and last return of the day.

## Estimators compared

| Estimator | Formula | Strength | Limitation |
| --- | --- | --- | --- |
| Realised vol (sum of squares) | √(Σ r² · P) | no mean; matches variance contracts | window length must be handled in P |
| Sample standard deviation | std(r) · √P | removes the mean | N−1 and the mean matter in short windows |
| Parkinson | √(mean ln(H/L)²/(4 ln 2) · P) | uses the high-low range | assumes no drift and continuous trading; ignores gaps |
| EWMA | √(λσ² + (1−λ)r²) | reacts quickly, forecast | λ is a choice |
| Implied volatility | inverted from option prices | forward-looking | a price, includes a risk premium |

## Pitfalls

- **Annualisation is the easy mistake.** Σ r² over 252 daily returns is already a year of variance. Multiplying by another 252 is wrong. Use P = 1 for a pre-aggregated sum you do not want scaled.
- **Window length.** A 20-day window with periods_per_year=252 returns √20 ≈ 4.5 times the annualised volatility. Use 252/20.
- **Microstructure.** Bid-ask bounce biases the sum of squares up as the sampling gets finer. One-second returns on a wide spread mostly measure the spread.
- **Jumps and overnight.** A close-to-open jump is one large r_i if you include it, and is invisible if you only pass the cash session. Neither choice is free.
- **Zeros and negative prices.** Log returns require positive prices. The function rejects the rest.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/realized-volatility/realized-volatility.py

```python
import numpy as np

def realized_vol(prices, periods_per_year=252) -> float:
    """Square root of summed squared log returns, scaled by periods_per_year.

    periods_per_year annualises a SINGLE window. Use 1 to return the
    un-annualised sqrt(sum of squares). Prices must be positive.
    For a window of N returns pass periods_per_year = P/N (P = periods per year); passing P annualises as if the window were one period.
    """
    px = np.asarray(prices, dtype=float)
    if px.size < 2 or not np.all(np.isfinite(px)) or np.any(px <= 0):
        raise ValueError("need at least two positive finite prices")
    if periods_per_year <= 0:
        raise ValueError("periods_per_year must be positive")
    r = np.diff(np.log(px))
    return float(np.sqrt(np.sum(r * r) * periods_per_year))
```

## FAQ

**How do I annualise a year of daily realized variances?**

Average the daily sums of squared intraday returns first (that average estimates average daily variance), then multiply by the number of sessions in a year and take the square root. Passing every intraday price of the year into this function with periods_per_year=252 multiplies a year of variance by 252.

**Why log returns?**

Squared log returns add up to integrated variance for a diffusion. Squared simple returns are close when the moves are small and are a different estimator when they are not. The function uses logs.

**How do I annualise the realised volatility of N daily returns?**

Take the mean of the squared returns and multiply by the number of periods in a year: variance = (P/N) Σ r². With the page's function, pass periods_per_year = P/N. Passing 252 for a 20-day window overstates volatility by √20 ≈ 4.5.

**What do variance futures settle on?**

On annualised realised variance, the mean squared log return with the mean assumed to be zero, scaled by a year's days. Cboe's S&P 500 Variance futures quote directly in variance points (return × 100, squared) with a $1 multiplier, so a 20% volatility strike corresponds to 400 and the payoff is linear in variance.

**Do variance futures exist for A-share indices?**

Not on CFFEX as of 2 December 2026, from its recent listing notices, which cover index futures and options only. Volatility exposure on A-shares can be approached with index options and ETF options; this page is educational and not a recommendation to trade them.

## Use it in a calculator

- [Implied Volatility Smile & Surface](https://quantcore-labs.com/tools/iv-smile/)
- [Monte Carlo Asset Simulator](https://quantcore-labs.com/tools/monte-carlo-asset-sim/)

## Related

- [Parkinson Volatility](https://quantcore-labs.com/glossary/parkinson-volatility/)
- [GARCH(1,1)](https://quantcore-labs.com/glossary/garch/)
- [Implied Volatility](https://quantcore-labs.com/glossary/implied-volatility/)

