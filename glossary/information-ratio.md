# Information Ratio

> Mean active return versus a benchmark, divided by the tracking error of that active return, and annualised. It scores how large and how steady the gap versus the benchmark was.
> URL: https://quantcore-labs.com/glossary/information-ratio/

Category: Performance & Risk Metrics. Term ID: `information-ratio`.

## Definition

Active return is the portfolio's periodic return minus the benchmark's periodic return over the same periods. The information ratio is the mean of that difference divided by its sample standard deviation, multiplied by sqrt(P). It is the Sharpe ratio of the active returns, with the benchmark playing the role of the risk-free asset and no extra cash rate. A positive ratio means the portfolio's sample average was above the benchmark. It does not say the average will stay there.

## Formula

```
a_t = R_port,t − R_bench,t
IR  = mean(a) / std(a, ddof=1) · sqrt(P)

Tracking error is the denominator before dividing into the mean: TE = std(a) · sqrt(P).
IR = mean(a) · sqrt(P) / TE, with TE in annualised units.
std(a) = 0 → NaN (the portfolio matched the benchmark exactly in-sample).
```

## Relation to other ratios

- [Tracking error](https://quantcore-labs.com/glossary/tracking-error/) is the annualised standard deviation alone. The information ratio puts the mean active return on top of it.
- The [information coefficient](https://quantcore-labs.com/glossary/information-coefficient/) is a cross-sectional correlation between a signal and later returns, not this time-series ratio. Grinold's approximation IR ≈ IC · sqrt(breadth) is a model that links them, not an identity in the data.
- A [Sharpe ratio](https://quantcore-labs.com/glossary/sharpe-ratio/) uses excess return over cash. An information ratio uses excess return over the benchmark you were hired to beat, or chose to compare with.

## Worked example

Ten daily returns for a portfolio and its benchmark, and the active return (portfolio minus benchmark):
| Day | Portfolio | Benchmark | Active |
| --- | --- | --- | --- |
| 1 | 1.2% | 1.0% | 0.2% |
| 2 | −0.4% | −0.6% | 0.2% |
| 3 | 0.7% | 0.8% | −0.1% |
| 4 | 0.1% | 0.0% | 0.1% |
| 5 | −0.9% | −1.1% | 0.2% |
| 6 | 1.5% | 1.2% | 0.3% |
| 7 | 0.3% | 0.4% | −0.1% |
| 8 | −0.2% | −0.3% | 0.1% |
| 9 | 0.6% | 0.5% | 0.1% |
| 10 | 0.4% | 0.2% | 0.2% |
- Mean active return = 0.120% per day. Sample standard deviation of the active returns = 0.132% per day.
- Tracking error (annualised) = 0.132% × √252 = **2.09%**.
- Annualised mean active return = 30.2% (arithmetic, ×252).
- Information ratio = 0.911 per day × √252 = **14.47**.
The ratio is the same as annualised mean active return divided by tracking error only because both are scaled consistently: 0.3024 / 0.0209 = 14.47. Ten days is a toy sample, and extrapolating it to a year gives absurd figures; the point is only the arithmetic.

## Two ways the ratio flatters a portfolio

2,000 synthetic three-year samples of daily returns (benchmark: 10% annual drift, 20% volatility; 3% idiosyncratic noise; seed 20261202). Each row reports the average over the 2,000 samples. Two common ways an information ratio flatters a portfolio with no skill:
| Case | Tracking error / residual vol | Average IR | Samples with IR > 0 |
| --- | --- | --- | --- |
| Portfolio = 1.2 × benchmark + noise (no alpha by construction) | 5.1% | 0.39 | 74% |
| Same portfolios, after regressing out beta (alpha / residual vol) | 3.0% | 0.00 | 51% |
| Portfolio = benchmark + noise, right (total-return) benchmark | 3.1% | 0.00 | 51% |
| Same portfolios, benchmark omits a 2.5% dividend yield (illustrative) | 3.1% | 0.85 | 93% |
In the first row the portfolio has no skill by construction, yet its average IR against the benchmark is positive because beta 1.2 earns an extra 0.2 × market return when the market drifts up; the reading depends on the sample, which is why only 74% of draws are positive and some are negative. In the last row the portfolio and the benchmark are the same up to noise, and the IR is positive on average purely because the benchmark leaves out dividends. A price-return index such as the headline CSI 300 omits dividends while a stock portfolio collects them, so compare with the total-return version of the index.

## How much history is enough?

An annualised information ratio measured over y years has a standard error of about 1/√y when active returns are i.i.d. (the same approximation as for a Sharpe ratio). The years of data needed before the measured IR is two or three standard errors from zero:
| True IR | Years for t = 2 | Years for t = 3 |
| --- | --- | --- |
| 0.3 | 44.4 | 100.0 |
| 0.5 | 16.0 | 36.0 |
| 0.8 | 7.1 | 16.0 |
| 1.0 | 4.0 | 9.0 |
A sustained IR of 0.5, which is already good for a long-only active manager, takes about 16 years to separate from zero at two standard errors.

## Report the tracking error too

The ratio does not tell you how much active risk is being run. A high IR on a tiny tracking error can come from a few basis points of average difference:
| Tracking error | Mean active return per year | Information ratio |
| --- | --- | --- |
| 2% | 1% | 0.50 |
| 4% | 2% | 0.50 |
| 8% | 4% | 0.50 |
| 8% | 1% | 0.12 |
Report the tracking error and the active return next to the ratio.

## A-share notes: benchmarks, long-only and frictions

- **Benchmark choice.** The CSI 300 (large caps), CSI 500 (mid caps) and CSI 1000 (small caps) behave differently, and so do the ChiNext and STAR indices (±20% daily limits). The same stock portfolio can look skilled against one and unskilled against another; pick the benchmark that matches the mandate, and use the total-return version.
- **Long-only active.** Most A-share index-enhancement mandates are long-only. Shorting individual stocks is largely unavailable to retail (securities lending via the refinancing channel has been suspended since 11 July 2024), so an underweight cannot exceed the stock's benchmark weight, which limits how much of the active bet can come from names expected to fall.
- **T+1 and limits.** Stocks bought today cannot be sold until the next session, and a stock locked at the daily limit (±10% main board, ±5% for risk-warning main-board stocks until 3 July 2026 and ±10% since 6 July 2026) may not be tradable. Benchmark returns include moves the portfolio could not trade, so these frictions show up as tracking error.
- **Costs.** Stamp duty of 0.05% on the sell side, plus commission, transfer fee and slippage, are real active-return deductions and should be inside the portfolio series before the ratio is computed.

## Information ratio next to related measures

| Measure | Return side | Risk side | What it can mislead about |
| --- | --- | --- | --- |
| Sharpe ratio | excess return over cash | volatility of the portfolio | no benchmark; rewards beta |
| Information ratio | excess return over a benchmark | tracking error | rewards benchmark mismatch and dividend omissions |
| Information coefficient | correlation of a signal and later returns | n/a | cross-sectional, not a time-series ratio |
| Alpha / residual volatility | intercept after regressing out beta | residual volatility | needs a model for the market factor |

## Pitfalls

- **The benchmark has to be the one that was investable on that timing.** Comparing a close-to-close portfolio with a benchmark that includes a return the portfolio could not have earned inflates the ratio.
- **Alignment.** Missing dates, dividends in one series only, or a different currency, all land in the active return. The function subtracts the two arrays as given.
- **A high IR on a tiny active risk** can be a few basis points of average difference and a tracking error that is mostly noise. Report the tracking error beside the ratio.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/information-ratio/information-ratio.py

```python
import numpy as np

def information_ratio(port, bench, periods=252) -> float:
    """Annualised information ratio of port minus bench.

    Sample standard deviation. Identical series return NaN.
    """
    active = np.asarray(port, dtype=float) - np.asarray(bench, dtype=float)
    if active.ndim != 1 or active.size < 2 or not np.all(np.isfinite(active)):
        raise ValueError("need at least two finite paired returns")
    if periods <= 0:
        raise ValueError("periods must be positive")
    sd = float(active.std(ddof=1))
    if sd == 0.0:
        return float("nan")
    return float(active.mean() / sd * np.sqrt(periods))
```

## FAQ

**How is this different from the information coefficient?**

The information coefficient correlates a cross-section of forecasts with a cross-section of outcomes on one date. The information ratio divides a time series of active returns by their standard deviation. Similar names, different objects.

**Should the active return include fees?**

If the question is what the investor kept versus the benchmark, yes. If the question is whether the holdings differed from the benchmark before costs, no. The function uses the two return series you pass in, so the choice of fees happens before the call.

**What is a good information ratio?**

There is no universal threshold. A common rule of thumb (Grinold and Kahn) calls 0.5 good and 1.0 exceptional for an active manager, but the value depends on the benchmark, the sample length and the costs. With i.i.d. active returns the standard error is about 1/√years, so an IR of 0.5 needs about 16 years of data to be two standard errors above zero.

**Can an information ratio be positive with no skill?**

Yes. In the synthetic samples above, portfolios with beta 1.2 and no alpha averaged an IR of 0.39 against their benchmark when it drifted up, and portfolios identical to the benchmark averaged 0.85 when the benchmark omitted dividends.

## Use it in a calculator

- [Performance & Drawdown Analytics](https://quantcore-labs.com/tools/performance-analytics/)
- [Markowitz Efficient Frontier](https://quantcore-labs.com/tools/portfolio-efficient-frontier/)
- [Factor IC Analyzer](https://quantcore-labs.com/tools/factor-ic/)

## Related

- [Tracking Error](https://quantcore-labs.com/glossary/tracking-error/)
- [Sharpe Ratio](https://quantcore-labs.com/glossary/sharpe-ratio/)
- [Information Coefficient (IC)](https://quantcore-labs.com/glossary/information-coefficient/)
- [Beta](https://quantcore-labs.com/glossary/beta/)

