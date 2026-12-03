# Maximum Drawdown

> The most negative peak-to-trough decline of an equity curve. A 25 percent decline is returned as −0.25, not as 0.25.
> URL: https://quantcore-labs.com/glossary/max-drawdown/

Category: Performance & Risk Metrics. Term ID: `max-drawdown`.

## Definition

Drawdown at each point is the equity divided by the highest equity seen so far, minus one. The maximum drawdown is the smallest of those numbers (the deepest loss from a peak). It is path dependent: the order of returns matters, not only their mean and variance. The function expects a positive equity curve, not a return series.

## Formula

```
DD_t = E_t / max_{s ≤ t} E_s − 1
MDD  = min_t DD_t

MDD ≤ 0. MDD = 0 means the equity curve never fell below a peak it had already set.
Recovery and the length of the drawdown are not part of this number.
```

## Using it next to a return ratio

- Sharpe and Sortino compress the path into moments. Maximum drawdown keeps one fact about the path: the worst decline from a high-water mark. Report both.
- The [performance calculator](https://quantcore-labs.com/tools/performance-analytics/) uses this definition and also reports how long the longest drawdown lasted. Duration is not in the function on this page.
- [Calmar](https://quantcore-labs.com/glossary/calmar-ratio/) divides annualised growth by the absolute value of this number.

## Worked example

An equity curve with eight points: 100, 110, 105, 120, 90, 95, 130, 117. At each point the drawdown is equity divided by the running peak, minus one.
| t | Equity | Running peak | Drawdown |
| --- | --- | --- | --- |
| 0 | 100 | 100 | 0.0% |
| 1 | 110 | 110 | 0.0% |
| 2 | 105 | 110 | −4.5% |
| 3 | 120 | 120 | 0.0% |
| 4 | 90 | 120 | −25.0% |
| 5 | 95 | 120 | −20.8% |
| 6 | 130 | 130 | 0.0% |
| 7 | 117 | 130 | −10.0% |
The deepest value is at t = 4: 90 / 120 − 1 = **−25.0%**, so max_drawdown returns −0.25. The later fall from 130 to 117 is only −10.0%, so it does not count even though it is the most recent. A 25% fall needs a gain of 1 / (1 − 0.25) − 1 = 33.3% to get back to the old peak, which is why the same drawdown figure feels worse than its size suggests.

## Recovering from a drawdown

Gain needed to recover from a drawdown of depth d is 1/(1 − d) − 1:
| Drawdown | Gain needed to recover |
| --- | --- |
| 5% | 5.3% |
| 10% | 11.1% |
| 20% | 25.0% |
| 30% | 42.9% |
| 50% | 100.0% |

## Why the sampling frequency matters

One synthetic five-year path (1210 daily returns, fat-tailed, 1.2% daily volatility, seed 20261202) marked at three frequencies. The underlying path is the same; only the points you look at change:
| Mark-to-market frequency | Points | Maximum drawdown |
| --- | --- | --- |
| Daily (every point) | 1211 | −29.4% |
| Weekly (every 5th point) | 243 | −27.7% |
| Monthly (every 21st point) | 58 | −28.8% |
Marking less often can only hide peaks and troughs, so a subsample of the daily points is never deeper than the daily figure (the weekly and monthly subsets differ, so they need not be ordered between themselves). Calmar on the daily curve (P = 242) is 0.40. Quote the frequency next to any drawdown figure.

## A-share notes: price limits, T+1 and stops

On the main board the daily price limit is ±10% (risk-warning "ST" stocks joined the 10% limit on 6 July 2026; they were ±5% before), and ±20% on ChiNext and STAR. The limit caps a single day. It does not cap the drawdown, for two reasons.
- **Consecutive locked days compound.** If a stock closes at limit-down several days in a row, the peak-to-trough loss is 1 − (1 − limit)^n.
- **You may not be able to sell.** A stock stuck at limit-down often has almost no buyers, and stocks bought today cannot be sold before the next trading day (T+1). A rule such as "exit if the drawdown reaches 10%" is measured on the closing price but executes later, possibly after further locked days.
| Consecutive limit-down closes | Drawdown, ±10% board | Drawdown, ±20% board |
| --- | --- | --- |
| 1 | 10.0% | 20.0% |
| 2 | 19.0% | 36.0% |
| 3 | 27.1% | 48.8% |
| 4 | 34.4% | 59.0% |
So a 10% stop on a ±10% stock that locks limit-down for three straight sessions has been run through to a 27.1% drawdown before the order can fill, and on a ±20% stock the same three sessions give 48.8%. A backtest that fills the stop at the first limit-down close understates the realised drawdown for exactly the stocks where it matters most. Daily closes also hide intraday swings that the close-to-close curve never shows.

## Drawdown next to other path summaries

| Summary | What it keeps from the path | Main blind spot |
| --- | --- | --- |
| Maximum drawdown | deepest peak-to-trough fall | ignores how long it lasted and how often it happened |
| Longest drawdown (duration) | time spent below the old peak | ignores depth |
| Average or ulcer-style drawdown | typical depth over time | not computed by this page's function |
| Calmar | CAGR divided by \|maximum drawdown\| | unstable: one crash dominates the denominator |

## Pitfalls

- **Sign.** The function returns a non-positive fraction. Taking abs is the caller's job when a report wants "25 percent drawdown" as a positive phrase. Calmar does that internally.
- **Equity, not returns.** Passing returns produces a meaningless ratio of small numbers. Compound the returns to equity first. The first point is a peak by definition, so a curve that falls immediately draws down from the starting level.
- **Sample length.** A longer window can only make the maximum worse or leave it unchanged, if it contains the shorter window. Comparing a one-year MDD with a ten-year MDD as if they were the same statistic favours the short window.
- **Mark-to-market frequency.** Daily equity and monthly equity do not share a maximum drawdown. Intra-month peaks are invisible on a monthly curve.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/max-drawdown/max-drawdown.py

```python
import numpy as np

def max_drawdown(equity) -> float:
    """Most negative peak-to-trough decline of a positive equity curve.

    Returns a fraction in [-1, 0]. A 25% decline is -0.25.
    """
    equity = np.asarray(equity, dtype=float)
    if equity.size == 0 or not np.all(np.isfinite(equity)) or np.any(equity <= 0):
        raise ValueError("equity must be non-empty, finite and positive")
    peak = np.maximum.accumulate(equity)
    return float((equity / peak - 1.0).min())
```

## FAQ

**Does the maximum drawdown say when it happened?**

No. It is a single fraction. The performance calculator on this site also reports the peak and trough dates and the longest time spent below a peak. Those need the whole drawdown path, not only its minimum.

**What if the curve ends at its low?**

The unrecovered decline is included. Maximum drawdown does not require the equity to have made a new high afterwards. A strategy that fell 40 percent and never recovered has a maximum drawdown of at least 40 percent.

**Why can a limit-down day not be the whole drawdown on an A-share stock?**

Because the limit applies per session. A stock that locks limit-down on consecutive days loses 1 − 0.9^n on the main board (27.1% after three days) and 1 − 0.8^n on ChiNext or STAR (48.8% after three days), and a T+1 holder may be unable to sell during the lock.

**Is a 25% maximum drawdown the same as needing a 25% gain?**

No. A 25% fall from a peak needs a gain of 1/(1 − 0.25) − 1, about 33.3%, to return to that peak.

## Use it in a calculator

- [Performance & Drawdown Analytics](https://quantcore-labs.com/tools/performance-analytics/)
- [Monte Carlo Asset Simulator](https://quantcore-labs.com/tools/monte-carlo-asset-sim/)

## Related

- [Calmar Ratio](https://quantcore-labs.com/glossary/calmar-ratio/)
- [Sharpe Ratio](https://quantcore-labs.com/glossary/sharpe-ratio/)
- [Value at Risk (VaR) and Expected Shortfall (ES)](https://quantcore-labs.com/glossary/var-expected-shortfall/)

