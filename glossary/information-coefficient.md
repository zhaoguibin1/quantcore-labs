# Information Coefficient (IC)

> The cross-sectional correlation between a factor's values and subsequent asset returns. Rank IC, its mean and ICIR are the standard first test of whether an alpha factor predicts returns.
> URL: https://quantcore-labs.com/glossary/information-coefficient/

Category: Factor Research & Alpha Evaluation. Term ID: `information-coefficient`.

## Definition

The information coefficient is the correlation, computed across assets on one date, between a factor's values and the returns those assets earn over the following holding period. Rank IC uses Spearman rank correlation, which is robust to outliers. A factor is judged on the time series of its IC: its mean, its stability (ICIR) and its statistical significance.

## Formula

```
IC_t      = corr( f_{i,t} , r_{i,t→t+h} )        across assets i on date t
Rank IC_t = corr( rank f_{i,t} , rank r_{i,t→t+h} )   (Spearman)

Mean IC   = (1/n) Σ_t IC_t
ICIR      = mean(IC) / std(IC)
t-stat    ≈ ICIR · √(n / h)        h-period overlapping returns, n dates

Fundamental law (Grinold):  IR ≈ IC · √breadth
```

## Institutional usage

- **Factor screening.** Rank IC is the first filter in most factor libraries. As a rough guide for daily-rebalanced equity factors, a mean rank IC of 0.02–0.05 with ICIR above about 0.5 is worth further work, subject to turnover and costs.
- **Decay analysis.** Computing IC for horizons h = 1, 5, 10, 20 shows how fast a signal decays, which sets the rebalance frequency.
- **Factor weighting.** Rolling mean IC or ICIR is a common input to dynamic factor weighting and to the expected-return scaling in mean-variance optimisation.

## Worked example

Five stocks on one date. Factor values 1, 2, 3, 4, 5 and next-period returns +1.0%, −0.5%, +2.0%, +0.4%, +3.0%. The return ranks are 3, 1, 4, 2, 5. The Pearson correlation is 0.568; the Spearman rank correlation is 0.500 (1 − 6·Σd²/(n(n²−1)) with Σd² = 10, n = 5 gives 1 − 60/120 = 0.500). One date gives one IC; the factor is judged on the series of daily ICs.
Now a synthetic panel: 300 stocks × 750 trading days (about three years), fat-tailed daily returns with 2% volatility clipped at ±10%, and a factor that is persistent day to day (autocorrelation 0.5) and genuinely predicts the next day's return. Rank IC from the page's functions at three execution lags:
| lag | Entry rule | Mean rank IC | Std of IC | ICIR | t-stat | Share of days IC > 0 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | trade at the signal-day close (not known until the close prints) | 0.0445 | 0.0599 | 0.74 | 20.3 | 75.6% |
| 1 | trade at close of t+1 | 0.0219 | 0.0572 | 0.38 | 10.5 | 63.2% |
| 2 | trade at close of t+2 | 0.0091 | 0.0570 | 0.16 | 4.4 | 56.1% |
The signal is fixed and only the entry date moves. Every day of delay costs about half of the IC, because the factor's information decays at the rate of its own autocorrelation (0.5 here). A researcher who evaluates at lag 0 sees an IC near 0.04; an investor who can fill only on the next session, once the close is known, is working with 0.022.

## Overlapping horizons

With a holding horizon of h = 5 days the forward returns of consecutive dates overlap, so daily ICs are serially correlated. On the same panel (lag 1): mean rank IC = 0.0138, ICIR = 0.24, naive t-stat = ICIR·√n = 6.6, overlap-adjusted t-stat = ICIR·√(n/h) = 3.0. The adjusted figure is smaller by √5 = 2.24 and is the one to quote.

## Untradeable names: limit-up and suspended stocks

On this panel 0.20% of stock-days close at the ±10% limit on the entry day (t+1), and those names cannot be bought at a sensible price. Rank IC at lag 1 with and without masking them: 0.0219 unmasked, 0.0221 masked. The difference is negligible here because limit hits are rare and unrelated to the factor in this simulation. In real A-share data the two can differ materially when the factor is correlated with limit-up events (momentum, sentiment and small-cap factors often are), because the unmasked IC then counts returns that nobody could capture. Run both and report the gap.

## From ICIR to a t-statistic

How ICIR turns into a t-statistic as the sample grows (daily IC, h = 1, t = ICIR·√n):
| ICIR | n = 60 days | n = 120 | n = 242 (one year) | n = 484 (two years) | Days needed for t = 3 |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2.3 | 3.3 | 4.7 | 6.6 | 100 |
| 0.5 | 3.9 | 5.5 | 7.8 | 11.0 | 36 |
| 0.8 | 6.2 | 8.8 | 12.4 | 17.6 | 15 |
These t-statistics assume independent daily ICs and a single, pre-specified factor. After screening hundreds of candidate factors, a t of about 3 or more is the usual bar rather than 2 (Harvey, Liu and Zhu, 2016); an ICIR of 0.3 needs 100 days to reach it, an ICIR of 0.5 needs 36 and 0.8 needs 15.

## IC and the fundamental law

Grinold's fundamental law, IR ≈ IC·√breadth, is an upper-bound style approximation with strong assumptions (independent bets, a perfect transfer from forecast to weights). On this panel with IC = 0.022, breadth = 300 stocks × 242 days = 72,600 bets a year gives IR ≈ 5.9. A simple equal-weight long-short of the top and bottom quintile (entry at t+1, no costs, synthetic data) realises an annualised information ratio of 4.3. The law is useful for ranking ideas by IC and breadth, not for forecasting the number you will achieve.

## A-share notes

- **Entry lag and T+1.** A signal computed from the close of day t can only be traded from the next session, which is why the page's function defaults to lag = 1; the table above shows what that costs a fast-decaying signal. T+1 adds a second constraint on the other end: a stock bought in that session cannot be sold before the one after, so a one-day horizon means holding through at least one more session.
- **Calendar.** There are about 242 trading days a year (242 in 2023, 2024 and 2026, 243 in 2025), which sets n in the t-statistic.
- **Price limits and suspensions.** Daily limits are ±10% on the main board (risk-warning "ST" stocks moved from ±5% to ±10% on 6 July 2026), ±20% on ChiNext and STAR and ±30% on the Beijing exchange. Names at the limit on the entry day, and suspended names, should be masked as in the example above. A factor history that spans the 2020 ChiNext move to ±20%, or the 2026 ST change, mixes regimes.
- **Costs.** IC is a gross measure. Stamp duty (0.05%, sell side only) plus commission, transfer fee and slippage make the net value of a high-turnover factor lower than its IC suggests.

## IC, ICIR and the information ratio

| Measure | What it is | Question it answers |
| --- | --- | --- |
| Information coefficient (IC) | cross-sectional correlation of signal and later return, per date | is the signal predictive at all? |
| ICIR | mean IC / std of IC | is that predictiveness stable over time? |
| Information ratio (IR) | mean active return / tracking error | did a portfolio built from it earn its risk? |

## Pitfalls

- **Look-ahead.** Forward returns must start after the signal is known. A factor computed from the close of t is not known until the close, so the earliest realistic fill is the next session, which is why the code defaults to `lag=1`. T+1 settlement is a separate rule: it only stops a share bought today from being sold today.
- **Untradeable names.** Suspended stocks, and A-share stocks that open at limit-up (for buys) or limit-down (for sells), should be masked out. Otherwise IC overstates what can actually be captured.
- **Overlapping horizons.** With h > 1 consecutive IC values share returns, so the naive t-stat is inflated. Use the √(n/h) adjustment shown here or Newey-West standard errors.
- **Size and industry exposure.** A factor that is mostly a small-cap or sector bet will show high IC in some regimes. Neutralise against size and industry before judging it.

## Python reference implementation

Requires numpy, pandas. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/information-coefficient/information-coefficient.py

```python
import numpy as np
import pandas as pd

def forward_returns(close: pd.DataFrame, horizon: int = 1, lag: int = 1) -> pd.DataFrame:
    """Forward return aligned to the signal date.
    close: dates x assets. A signal computed at the close of t is traded at t+lag
    (lag=1: trade on the session after the signal is known) and held for `horizon` periods."""
    return close.shift(-lag - horizon) / close.shift(-lag) - 1

def information_coefficient(factor: pd.DataFrame, fwd_ret: pd.DataFrame,
                            method: str = "rank", min_obs: int = 20) -> pd.Series:
    """Cross-sectional IC per date, fully vectorised (no per-date loop).
    method="rank" gives Spearman rank IC; "pearson" gives normal IC."""
    f, r = factor.align(fwd_ret, join="inner")
    valid = f.notna() & r.notna()
    f, r = f.where(valid), r.where(valid)
    if method == "rank":
        f, r = f.rank(axis=1), r.rank(axis=1)
    f = f.sub(f.mean(axis=1), axis=0)
    r = r.sub(r.mean(axis=1), axis=0)
    ic = (f * r).sum(axis=1) / np.sqrt((f ** 2).sum(axis=1) * (r ** 2).sum(axis=1))
    return ic.where(valid.sum(axis=1) >= min_obs)

def ic_summary(ic: pd.Series, horizon: int = 1) -> dict:
    """Mean IC, ICIR and an approximate t-stat. Overlapping horizons share
    information, so the effective sample size is taken as n / horizon."""
    ic = ic.dropna()
    n, m, s = len(ic), ic.mean(), ic.std(ddof=1)
    return {"n": n, "mean_ic": m, "ic_std": s, "icir": m / s,
            "t_stat": m / s * np.sqrt(n / horizon), "hit_rate": (ic > 0).mean()}
```

## FAQ

**What is a good IC value?**

For daily or weekly equity factors, a mean rank IC around 0.03–0.05 is typically considered meaningful, and ICIR above 0.5 indicates a stable signal. Values much higher than 0.1 on broad universes usually point to look-ahead bias or a data error.

**Should I use rank IC or Pearson IC?**

Rank IC is the default because it is robust to outliers and to the non-normal cross-section of returns. Pearson IC is closer to what a linear model captures and is useful when factor values are already standardised and winsorised.

**What IC is good in A-shares?**

There is no universal threshold. As a rough guide, a mean rank IC of 0.02 to 0.05 with a stable ICIR is the range where factors are usually worth more work, but the useful number depends on turnover, costs, the universe and how many factors were screened. A value far above 0.1 on a broad daily universe more often indicates look-ahead bias or a data error.

**Does a delayed entry change IC?**

Yes. On the synthetic panel above, delaying entry by one day cut the mean rank IC from 0.044 to 0.022, because the signal decays at about half its strength per day. Real signals decay at different rates; measure the decay curve for yours.

## Use it in a calculator

- [Factor IC Analyzer](https://quantcore-labs.com/tools/factor-ic/)
- [Portfolio Style Exposure Analyzer](https://quantcore-labs.com/tools/style-exposure/)

## Related

- [Hurst Exponent (H)](https://quantcore-labs.com/glossary/hurst-exponent/)
- [Volume-Weighted Average Price (VWAP)](https://quantcore-labs.com/glossary/vwap/)
- [Vectorised Daily Backtest with A-share Trading Constraints](https://quantcore-labs.com/code/vectorized-backtest/)
- [Amihud Illiquidity Measure (ILLIQ)](https://quantcore-labs.com/glossary/amihud-illiquidity/)

