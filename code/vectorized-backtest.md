# Vectorised Daily Backtest with A-share Trading Constraints

> A daily long-only backtest core that vectorises over the whole stock universe. It blocks look-ahead by construction and handles suspensions, limit-up and limit-down untradability and turnover costs. A Polars version is included for the unconstrained case.
> URL: https://quantcore-labs.com/code/vectorized-backtest/

Category: Backtesting. Snippet ID: `vectorized-backtest`.

## What it does

The backtest turns a dates × stocks boolean signal into equal-weight holdings and daily net returns. Every operation is vectorised across stocks. Only the loop over dates remains, because whether a stock can be bought or sold today depends on what is already held: a stock stuck at limit-down cannot be sold and stays in the book. Orders decided at the close of day t execute at the close of t+1, so a signal can never use the return it trades on.

## Approach

```
Timing:   signal[t] (data ≤ close t) → order at close t+1 → earns close(t+1) → close(t+2)

want_t    = signal_{t−1}
held_t    = enter if want ∧ ¬held ∧ buyable_t ;  exit if ¬want ∧ held ∧ sellable_t
weight_t  = held_t / Σ held_t
gross_t   = Σ_i weight_{t−1,i} · r_{t,i}
turnover_t= Σ_i |weight_{t,i} − weight_{t−1,i}|
net_t     = gross_t − turnover_t · cost_bps / 10⁴
```

## What the tests check

- Net returns match a naive per-stock, per-day loop to within 1e−17.
- The Polars version matches the pandas version when every stock is tradable.
- **Look-ahead probe.** Two hypothetical signals were run. One uses only the next day's return, which this timing can never capture; it earns about zero (0.03% per day, which is noise). The other uses the return two days ahead, which this timing does capture; it earns 1.6% per day, the size of gain that look-ahead leaks would produce.

## Asymmetric A-share trading costs

The page's `cost_bps` is one number applied to every unit of turnover. Real A-share costs are asymmetric, because stamp duty falls only on the sell. Illustrative one-way costs in basis points (commission and slippage are assumptions you should replace with your own; stamp duty is the statutory 0.05% since 28 August 2023):
| Component | Buy (bp) | Sell (bp) |
| --- | --- | --- |
| Commission (illustrative) | 2.5 | 2.5 |
| Securities transfer fee (about 0.001%) | 0.1 | 0.1 |
| Stamp duty (0.05%, seller only) | 0 | 5.0 |
| Slippage (illustrative) | 5.0 | 5.0 |
| Total one-way | 7.6 | 12.6 |
Because `cost_bps` is charged on one-way turnover, the default 15 bp means 30 bp for a round trip, against 20.2 bp here (10.1 bp per side on average). Which is closer to reality depends on your slippage, which varies with the stock, the order size and the time of day. The point is the split: the sell leg costs 5.0 bp more than the buy leg because of stamp duty.

## What frictions do to a signal with no skill

A synthetic panel of 100 stocks over 800 days (fat-tailed daily returns with 2% volatility, clipped at ±10%, seed 20261202). The signal is a 20-day-return top-quintile rule, recomputed every five days, with no predictive power by construction, so all differences below come from frictions rather than skill. Annualised with 242 days:
| Run | Sharpe | Mean net return per year | Cost drag per year |
| --- | --- | --- | --- |
| No tradability flags, no costs | 0.35 | 2.1% | — |
| With limit-up / limit-down flags, no costs | 0.36 | 2.2% | — |
| Flags + flat cost_bps = 15 | −0.56 | −3.4% | 5.54% |
| Flags + buy 7.6 bp / sell 12.6 bp | −0.26 | −1.5% | 3.72% |
Average annual one-way turnover is 36.9× capital. About 0.13% of stock-days close limit-up and 0.13% limit-down on this panel (flags from the helper below, which rounds limit prices to ¥0.01). With these assumed rates the asymmetric model charges 372 bp a year against 554 bp for the flat 15 bp, simply because the assumed per-side average of 10.1 bp is lower than 15 bp; with higher slippage the ordering flips. The structural difference is that the asymmetric version charges the sell leg more than the buy leg. Replace the assumed commission and slippage with your own before reading any of these numbers.

## T+1 and the execution timing

Because orders decided at the close of t execute at the close of t+1, a position opened at a close can first be closed at the next close, so this timing already respects T+1 for stocks. If you switch to open or intraday execution, enforce it explicitly: do not let `tradable_sell` be true for a stock bought in the same session.

## Deriving limit flags correctly

The page says to derive limit-up and limit-down from the previous close and the board's limit. Two details cause silent errors: limit prices are rounded to the ¥0.01 tick (¥3.33 × 1.10 = ¥3.663 becomes ¥3.66, and ¥3.66 × 0.90 = ¥3.294 becomes ¥3.29), and the limit depends on the board and the date. Current limits are ±10% on the main board, ±20% on ChiNext and STAR, ±30% on the Beijing exchange, and since 6 July 2026 also ±10% for risk-warning ("ST") main-board stocks (they were ±5% before; ChiNext and STAR risk-warning stocks were already ±20%). A history that spans the change needs a date-dependent limit table, which the helper accepts as a DataFrame.

## Cost treatments compared

| Cost treatment | How it works | When it is enough | Limitation |
| --- | --- | --- | --- |
| Flat cost_bps | one number on total turnover | simple; fine for rough ranking | misses the sell-only stamp duty |
| Buy / sell costs (backtest_costs) | separate rates on buys and sells | matches A-share fee structure | needs buy and sell turnover separately |
| Market-impact model | cost grows with trade size and liquidity | needed for large orders | needs volume data and a model (see the capacity tool) |

## Pitfalls

- **Costs.** A-share stamp duty is charged on sells only (0.05% since 28 August 2023), plus commission and slippage. A single symmetric `cost_bps` is an approximation; use separate buy and sell rates for precision.
- **Prices.** Use dividend- and split-adjusted closes, such as back-adjusted 后复权 prices, or returns will show false jumps.
- **Survivorship.** Include delisted stocks and the universe as it was on each date, not today's constituents.
- **Close execution is optimistic.** Trading exactly at the close ignores closing-auction impact. Stress-test with next-day VWAP or open execution.
- **Tradability flags.** Derive limit-up and limit-down from the previous close and the board's limit (±10% main board, ±20% ChiNext/STAR, ±30% Beijing; risk-warning main-board stocks were ±5% until 3 July 2026 and are ±10% since 6 July 2026, so use a date-dependent limit table). A close at the limit price is the usual proxy for "could not trade in that direction".

## Python reference implementation

Requires numpy, pandas, polars. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/code/vectorized-backtest/vectorized-backtest.py

```python
import numpy as np
import pandas as pd

def backtest(signal: pd.DataFrame, close: pd.DataFrame, tradable_buy: pd.DataFrame,
             tradable_sell: pd.DataFrame, cost_bps: float = 15.0) -> pd.DataFrame:
    """Daily long-only, equal-weight backtest, dates x stocks, no Python loop over assets.

    signal[t]        : True = want to hold, decided with data up to the close of t
    tradable_buy[t]  : can buy at the close of t   (A-shares: not suspended, not at limit-up)
    tradable_sell[t] : can sell at the close of t  (not suspended, not at limit-down)
    Orders for signal[t] execute at the close of t+1; returns are close-to-close.
    cost_bps is charged on one-way turnover (commission + stamp duty + slippage)."""
    want = signal.shift(1).fillna(False).astype(bool)          # no look-ahead
    held = np.zeros(signal.shape[1], dtype=bool)
    hold = np.zeros(signal.shape, dtype=bool)
    tb, ts, w = tradable_buy.to_numpy(bool), tradable_sell.to_numpy(bool), want.to_numpy(bool)
    for t in range(len(signal)):                                # loop over dates only
        held = np.where(w[t] & ~held & tb[t], True, held)       # enter if allowed
        held = np.where(~w[t] & held & ts[t], False, held)      # exit if allowed (else stuck)
        hold[t] = held
    n = hold.sum(axis=1, keepdims=True)
    weight = pd.DataFrame(np.divide(hold, n, out=np.zeros(hold.shape), where=n > 0),
                          index=signal.index, columns=signal.columns)
    ret = close.pct_change(fill_method=None).fillna(0.0)
    gross = (weight.shift(1).fillna(0.0) * ret).sum(axis=1)      # weight set at close t earns t+1
    turnover = weight.diff().abs().sum(axis=1).fillna(weight.abs().sum(axis=1))
    net = gross - turnover * cost_bps / 1e4
    return pd.DataFrame({"gross": gross, "turnover": turnover, "net": net,
                         "equity": (1 + net).cumprod(), "n_held": n.ravel()})

def backtest_polars(signal_long, cost_bps: float = 15.0):
    """Polars version for the simple case (always tradable) on long data with columns
    date, code, close, signal. Same timing convention as backtest()."""
    import polars as pl
    df = (signal_long.sort("code", "date")
          .with_columns(want=pl.col("signal").shift(1).over("code").fill_null(False),
                        ret=(pl.col("close") / pl.col("close").shift(1) - 1).over("code").fill_null(0.0))
          .with_columns(n=pl.col("want").sum().over("date"))
          .with_columns(weight=pl.when(pl.col("n") > 0).then(pl.col("want").cast(pl.Float64) / pl.col("n")).otherwise(0.0))
          .with_columns(w_prev=pl.col("weight").shift(1).over("code").fill_null(0.0)))
    daily = (df.group_by("date").agg(gross=(pl.col("w_prev") * pl.col("ret")).sum(),
                                     turnover=(pl.col("weight") - pl.col("w_prev")).abs().sum())
             .sort("date")
             .with_columns(net=pl.col("gross") - pl.col("turnover") * cost_bps / 1e4))
    return daily.with_columns(equity=(1 + pl.col("net")).cum_prod())

def limit_flags(close: pd.DataFrame, limit) -> tuple:
    """Limit-up and limit-down flags from the previous close.

    limit: a fraction (0.10) or a DataFrame/Series of per-stock-per-day fractions
    (0.10 main board, 0.20 ChiNext/STAR, 0.30 Beijing; risk-warning main-board
    stocks are 0.10 from 2026-07-06 and were 0.05 before). Limit prices are
    rounded to the 0.01 yuan tick. A close at the limit price counts as locked.
    Returns (limit_up, limit_down) boolean frames; the first row is False.
    """
    prev = close.shift(1)
    up_px = (prev * (1.0 + limit)).round(2)
    dn_px = (prev * (1.0 - limit)).round(2)
    up = (close.round(2) >= up_px) & prev.notna()
    dn = (close.round(2) <= dn_px) & prev.notna()
    return up.fillna(False), dn.fillna(False)

def a_share_cost_bps(commission_bps=2.5, slippage_bps=5.0, stamp_bps=5.0, transfer_bps=0.1) -> tuple:
    """(buy_bps, sell_bps) one-way costs. Stamp duty is charged on sells only
    (0.05% since 2023-08-28). The default commission and slippage are
    illustrative, not quotes."""
    buy = commission_bps + slippage_bps + transfer_bps
    return buy, buy + stamp_bps

def backtest_costs(signal, close, tradable_buy, tradable_sell, buy_bps=7.6, sell_bps=12.6):
    """Same timing and holdings as backtest(), with separate buy and sell costs.
    Returns the backtest frame plus buy_turnover and sell_turnover columns."""
    want = signal.shift(1).fillna(False).astype(bool)
    held = np.zeros(signal.shape[1], dtype=bool); hold = np.zeros(signal.shape, dtype=bool)
    tb, ts, w = tradable_buy.to_numpy(bool), tradable_sell.to_numpy(bool), want.to_numpy(bool)
    for t in range(len(signal)):
        held = np.where(w[t] & ~held & tb[t], True, held)
        held = np.where(~w[t] & held & ts[t], False, held)
        hold[t] = held
    n = hold.sum(axis=1, keepdims=True)
    weight = pd.DataFrame(np.divide(hold, n, out=np.zeros(hold.shape), where=n > 0), index=signal.index, columns=signal.columns)
    ret = close.pct_change(fill_method=None).fillna(0.0)
    gross = (weight.shift(1).fillna(0.0) * ret).sum(axis=1)
    dw = weight.diff().fillna(weight)
    buy_to, sell_to = dw.clip(lower=0).sum(axis=1), (-dw).clip(lower=0).sum(axis=1)
    net = gross - buy_to * buy_bps / 1e4 - sell_to * sell_bps / 1e4
    return pd.DataFrame({"gross": gross, "buy_turnover": buy_to, "sell_turnover": sell_to, "net": net,
                         "equity": (1 + net).cumprod(), "n_held": n.ravel()})
```

## FAQ

**Why is there still a loop over dates?**

Holdings are path-dependent once trading constraints exist: a stock at limit-down cannot be sold, so whether it is held today depends on yesterday's holdings. The loop runs over dates only, with every operation inside vectorised across the whole universe, so a 20-year daily backtest on 5,000 stocks is about 5,000 vectorised steps.

**How do I avoid look-ahead bias?**

Shift every signal by at least one period before it can affect positions, and decide the execution price in advance. In this code a signal formed at the close of t trades at the close of t+1 and first earns the t+1 to t+2 return; the test suite checks that a signal built from the t to t+1 return earns nothing.

**How do I model A-share stamp duty in a vectorised backtest?**

Charge it on sells only: 0.05% of sale value since 28 August 2023 (0.1% before). With a turnover frame split into buys and sells, apply a buy rate of commission plus slippage and a sell rate of that plus 5 bp, as backtest_costs does. In the synthetic run above this changed the annual cost drag from 554 bp (flat 15 bp) to 372 bp.

**What are the daily price limits for A-share stocks now?**

Main-board stocks are limited to ±10% of the previous close, including risk-warning (ST) stocks since 6 July 2026 (they were ±5% before). ChiNext and STAR stocks are ±20%, Beijing-exchange stocks ±30%. Newly listed stocks have no limit for their first five sessions on the main board, ChiNext and STAR, and on their first day on the Beijing exchange.

**Does this backtest respect T+1?**

Yes for close-to-close execution: a position opened at one close can only be closed at the next close at the earliest. For open or intraday fills you must add the rule yourself.

## Use it in a calculator

- [Performance & Drawdown Analytics](https://quantcore-labs.com/tools/performance-analytics/)

## Related

- [Information Coefficient (IC)](https://quantcore-labs.com/glossary/information-coefficient/)
- [Value at Risk (VaR) and Expected Shortfall (ES)](https://quantcore-labs.com/glossary/var-expected-shortfall/)
- [Amihud Illiquidity Measure (ILLIQ)](https://quantcore-labs.com/glossary/amihud-illiquidity/)

