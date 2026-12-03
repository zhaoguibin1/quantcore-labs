# Sharpe Ratio

> Mean excess return divided by the standard deviation of excess return, annualised by the square root of the number of periods per year. The same definition as the performance calculator on this site.
> URL: https://quantcore-labs.com/glossary/sharpe-ratio/

Category: Performance & Risk Metrics. Term ID: `sharpe-ratio`.

## Definition

The Sharpe ratio asks how much excess return a series delivered per unit of volatility. Excess is the periodic return minus a periodic risk-free rate. The rate used here is an annual rate converted by compound interest, (1 + r_f)^(1/P) − 1, not a simple r_f/P. Volatility is the sample standard deviation (divide by n − 1). Annualisation multiplies by sqrt(P). A higher number means more excess return per unit of variability in that sample. It is not a forecast and it is not a certificate of skill.

## Formula

```
r_f,period = (1 + r_f,annual) ^ (1/P) − 1
excess_t   = R_t − r_f,period

Sharpe = mean(excess) / std(excess, ddof=1) · sqrt(P)

P = 252 by default, 242 for China A-shares, 365 for a crypto-style calendar.
std = 0 → the ratio is undefined (returned as NaN).
```

## Conventions that change the number

- The [performance calculator](https://quantcore-labs.com/tools/performance-analytics/) uses this compounding convention, sample standard deviation, and the same sqrt(P) annualisation. The glossary function is written to match it.
- Some published Sharpes subtract r_f/P, or divide by the population standard deviation, or leave the ratio un-annualised. Those are different statistics. Quote P and the risk-free treatment next to the number.
- Downside-only volatility is the [Sortino ratio](https://quantcore-labs.com/glossary/sortino-ratio/). Active return over tracking error is the [information ratio](https://quantcore-labs.com/glossary/information-ratio/).

## Worked example

Ten daily returns, in percent: 1.2, −0.4, 0.7, 0.1, −0.9, 1.5, 0.3, −0.2, 0.6, 0.4. Take a 2 percent annual risk-free rate and P = 252.
- Per-period risk-free rate: (1.02)^(1/252) − 1 = 0.00786% per day (simple division would give 0.00794%).
- Mean excess return = 0.3221% per day. Sample standard deviation of the excess returns = 0.7243% per day.
- Per-period ratio = 0.4448. Multiply by sqrt(252) = 15.8745 to annualise: **Sharpe = 7.061**.
The same ten numbers give different "Sharpe ratios" depending on the convention, which is why P and the risk-free treatment belong next to the figure:
| Convention (same ten returns) | Sharpe |
| --- | --- |
| Page convention: compounded r_f, ddof=1, P=252 | 7.061 |
| Same data, simple r_f/P instead of compounding | 7.059 |
| Same data, population std (ddof=0) | 7.443 |
| Same data, P=242 (China A-share calendar) | 6.912 |
| Same data, not annualised (per-period ratio) | 0.445 |
Ten observations is far too few to say anything about skill; it is small enough to check by hand, which is the point of the example.

## How noisy is a measured Sharpe ratio?

A synthetic return stream with a true annualised Sharpe of exactly 1.0 (daily volatility 1%, i.i.d. normal, zero risk-free rate, P = 252), re-drawn 5,000 times for each history length. The Sharpe computed on each draw:
| Years of daily data | Std. dev. of measured Sharpe | sqrt((1 + SR²/(2P)) / years) | 5th to 95th percentile | Draws with measured Sharpe ≤ 0 |
| --- | --- | --- | --- | --- |
| 1 | 1.00 | 1.00 | −0.61 to 2.69 | 15.8% |
| 3 | 0.58 | 0.58 | 0.06 to 1.93 | 4.0% |
| 5 | 0.45 | 0.45 | 0.25 to 1.74 | 1.3% |
With one year of data the measured number for a true-1.0 strategy routinely lands anywhere between about −0.6 and 2.7. The closed-form column is the i.i.d. approximation for the standard error of an annualised Sharpe (Lo, 2002), written for P periods per year; with P = 252 it is almost exactly 1 / sqrt(years), and the simulation agrees because the simulated returns are i.i.d. Real returns with autocorrelation, fat tails or smoothing will be noisier, not tighter.

## A-share notes: calendar, price limits and costs

Three A-share details change how a Sharpe ratio should be computed and read.
- **P.** The Shanghai and Shenzhen exchanges traded 242 days in 2023, 242 in 2024, 243 in 2025 and 242 in 2026, so P = 242 is the usual choice; using 252 inflates sqrt(P) by 2.0%.
- **T+1 and price limits.** Stocks bought today cannot be sold until the next trading day, and daily moves are capped at ±10% on the main board (since 6 July 2026 that includes risk-warning "ST" stocks, which were ±5% before), ±20% on ChiNext and STAR, and ±30% on the Beijing exchange. Close-to-close returns of a stock that locks at the limit understate the loss you could not avoid and overstate how smoothly you could have exited, so a Sharpe built on them is flattering for strategies that hold limit-prone names.
- **Trading costs are not in the ratio unless you put them there.** Stamp duty is 0.05% on the seller only (halved from 0.1% on 28 August 2023), plus a securities transfer fee of about 0.001% on each side and a negotiated commission. The table assumes an illustrative 0.025% commission and 0.05% slippage per side, so a round trip costs 0.202%.
Illustrative effect of turnover on a strategy that earns 15% a year gross with 12% annual volatility (gross Sharpe 1.25 at a zero risk-free rate). Turnover is one-way traded value as a multiple of capital per year:
| One-way turnover per year | Cost drag per year | Net return | Gross Sharpe | Net Sharpe |
| --- | --- | --- | --- | --- |
| 5× | 0.51% | 14.49% | 1.25 | 1.21 |
| 20× | 2.02% | 12.98% | 1.25 | 1.08 |
| 60× | 6.06% | 8.94% | 1.25 | 0.74 |
| 120× | 12.12% | 2.88% | 1.25 | 0.24 |
The costs are subtracted from the return and leave the volatility unchanged here, which is a simplification. The point is the shape: a ratio that looks respectable before costs can vanish at high turnover, and A-share stamp duty makes the sell leg more expensive than the buy leg.

## Sharpe and its relatives

How the Sharpe ratio sits next to its relatives on this site:
| Ratio | Numerator | Denominator | What counts as risk |
| --- | --- | --- | --- |
| Sharpe | excess over cash | sample std of excess | all volatility, up and down |
| Sortino | excess over a target (MAR) | root-mean-square of shortfalls, over all periods | only downside |
| Information ratio | excess over a benchmark | tracking error | volatility of the gap |
| Calmar | CAGR | \|maximum drawdown\| | one worst episode |

## Pitfalls

- **It is a sample moment.** A short window, or a window that happens to contain one regime, moves the ratio a lot. It does not carry a promise about the next window.
- **Volatility is not the risk you may care about.** Two series with the same Sharpe can have very different [drawdowns](https://quantcore-labs.com/glossary/max-drawdown/) and tail losses. See also [VaR and expected shortfall](https://quantcore-labs.com/glossary/var-expected-shortfall/).
- **Illiquid and smoothed returns look better.** A series that only updates occasionally understates standard deviation and overstates Sharpe. The same is true of a backtest that ignores costs.
- **Annualising assumes i.i.d. periods.** Strong autocorrelation makes sqrt(P) the wrong scaling. The function still multiplies by sqrt(P); the assumption is yours to check.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/sharpe-ratio/sharpe-ratio.py

```python
import numpy as np

def sharpe_ratio(returns, rf_annual=0.0, periods=252) -> float:
    """Annualised Sharpe ratio.

    rf_annual is compounded to a per-period rate: (1 + rf_annual) ** (1/periods) - 1.
    Volatility is the sample standard deviation of excess returns. Zero volatility
    returns NaN. This matches /tools/performance-analytics/.
    """
    r = np.asarray(returns, dtype=float)
    r = r[np.isfinite(r)]
    if r.size < 2:
        raise ValueError("need at least two finite returns")
    if periods <= 0:
        raise ValueError("periods must be positive")
    rf = (1.0 + rf_annual) ** (1.0 / periods) - 1.0
    excess = r - rf
    sd = float(excess.std(ddof=1))
    if sd == 0.0:
        return float("nan")
    return float(excess.mean() / sd * np.sqrt(periods))
```

## FAQ

**Why compound the risk-free rate instead of dividing by 252?**

An annual rate of 2 percent is not 2/252 per day under compound interest. The per-period rate that compounds back to 2 percent is (1.02)^(1/252) − 1, which is slightly less than 2/252. The difference is small at low rates and is the convention the performance calculator on this site uses.

**Is a Sharpe ratio of 1 good?**

It means the sample's mean excess return equalled its annualised volatility. Whether that is attractive depends on the sample, the costs that were left out, and the drawdowns. The ratio is not a threshold for taking a position.

**What Sharpe ratio is realistic after costs?**

There is no universal number. The measured value depends on the sample, the sampling frequency, the costs included and how many variants were tried before this one was reported. In the simulation above, a strategy with a true Sharpe of 1.0 measured between about −0.6 and 2.7 on one year of daily data, so a single-year figure says little.

**Should I use 242 or 252 for China A-shares?**

The calendar determines it. The Chinese exchanges had 242 trading days in 2023, 2024 and 2026 and 243 in 2025, so 242 matches the market; 252 is the US convention. The choice scales the annualised ratio by sqrt(252/242), about 2.0 percent.

## Use it in a calculator

- [Performance & Drawdown Analytics](https://quantcore-labs.com/tools/performance-analytics/)
- [Markowitz Efficient Frontier](https://quantcore-labs.com/tools/portfolio-efficient-frontier/)

## Related

- [Sortino Ratio](https://quantcore-labs.com/glossary/sortino-ratio/)
- [Information Ratio](https://quantcore-labs.com/glossary/information-ratio/)
- [Maximum Drawdown](https://quantcore-labs.com/glossary/max-drawdown/)
- [Value at Risk (VaR) and Expected Shortfall (ES)](https://quantcore-labs.com/glossary/var-expected-shortfall/)

