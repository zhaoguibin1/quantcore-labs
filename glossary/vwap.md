# Volume-Weighted Average Price (VWAP)

> The ratio of cumulative traded value to cumulative volume over a horizon. The standard benchmark for judging institutional execution quality.
> URL: https://quantcore-labs.com/glossary/vwap/

Category: Execution & Market Microstructure. Term ID: `vwap`.

## Definition

VWAP is the average price of all trades over a period, with each trade weighted by its size. It equals total traded value divided by total traded volume.

## Formula

```
VWAP = Σᵢ pᵢ·vᵢ / Σᵢ vᵢ

pᵢ : price of trade i        (bar data: typical price (H + L + C) / 3)
vᵢ : volume of trade i
Σ  : over all trades in the horizon (usually one session, reset at the open)

Execution cost vs. VWAP (bps) = side × (P̄_fill − VWAP) / VWAP × 10⁴
side = +1 for buys, −1 for sells; positive = worse than benchmark
```

## Institutional usage

- **Execution benchmark.** Brokers and buy-side trading desks report slippage against interval VWAP. Beating VWAP on a buy means the average fill came in below it.
- **VWAP algorithms.** These split a parent order across the day in proportion to a forecast intraday volume profile, so the fills track the market's own VWAP. The main risk is a bad volume forecast.
- **Intraday signal.** Price relative to running VWAP is a common mean-reversion and trend filter. Anchored VWAP measures from a chosen event, such as earnings or a gap.

## Worked example

Six prints in one session (price in yuan, volume in shares):
| Trade | Price | Volume | Price × volume |
| --- | --- | --- | --- |
| 1 | 10.00 | 1,000 | 10,000.00 |
| 2 | 10.04 | 500 | 5,020.00 |
| 3 | 10.02 | 4,000 | 40,080.00 |
| 4 | 10.10 | 800 | 8,080.00 |
| 5 | 10.06 | 300 | 3,018.00 |
| 6 | 10.08 | 2,400 | 24,192.00 |
- Total traded value = 90,390.00; total volume = 9,000. **VWAP = 90,390.00 / 9,000 = 10.0433.**
- The plain average of the six prices (a TWAP-style mean, if the prints were equally spaced in time) is 10.0500. VWAP is lower because the largest prints, 4,000 and 2,400 shares, happened at 10.02 and 10.08 rather than at the highest price of 10.10.
- A buy order of 4,000 shares filled in three pieces (2,000 at 10.03, 1,000 at 10.07, 1,000 at 10.05) has an average fill of 10.0450. Against VWAP that is +1.66 bp for a buy, which is a cost when positive. The same fills on a sell would be −1.66 bp (a gain).

## Bar-based versus trade-level VWAP

Synthetic 20,000 one-second prints (about 5.6 hours, prices on the ¥0.01 grid, heavy-tailed sizes, seed 20261202). VWAP three ways:
| Method | VWAP (yuan) | Difference from trade-level VWAP |
| --- | --- | --- |
| Every print | 19.4337 | 0.00 bp |
| 5-minute bars, typical price (H + L + C)/3 | 19.4345 | +0.38 bp |
| 5-minute bars, close only | 19.4325 | −0.63 bp |
On this path the approximation error is a fraction of a basis point to about a basis point, small next to typical execution costs but not zero, and it grows with coarser bars and with trending prices. That is why the page recommends tick data for cost attribution.

## VWAP versus TWAP schedules on a U-shaped day

A synthetic day of 237 one-minute slots (the A-share continuous sessions 09:30–11:30 and 13:00–14:57), a U-shaped expected volume profile (about seven times busier at the open and close than mid-session), a driftless price with 2% daily volatility, and per-minute volume noise (log standard deviation 0.5). A 100,000-share buy is sliced three ways and compared with the day's VWAP. 2,000 simulated days:
| Schedule | Mean slippage vs VWAP (bp) | Std. dev. (bp) | 95th percentile of \|slippage\| (bp) |
| --- | --- | --- | --- |
| TWAP schedule (equal slices) | +0.03 | 19.0 | 37.5 |
| VWAP schedule using the average volume profile | −0.05 | 3.8 | 7.8 |
| VWAP schedule with a mis-estimated profile (30% noise) | −0.07 | 4.4 | 9.1 |
Every schedule is centred on zero because the price has no drift in this simulation. What changes is the spread: slicing by the expected volume curve tracks the benchmark much more tightly than equal slices, and a distorted curve sits in between. Slicing by the realised volume would match the benchmark exactly, but that is hindsight, not a schedule. With a real price trend the mean would not be zero, and with a large order the benchmark itself moves because you are part of it.

## A-share notes: sessions, limits, T+1 and costs

- **Sessions and auctions.** Continuous trading runs 09:30–11:30 and 13:00–14:57 on both exchanges, with an opening call auction at 09:15–09:25 and a closing call auction at 14:57–15:00. State whether the benchmark VWAP includes the auction prints, because the closing auction can carry a large share of the day's volume.
- **Price limits.** If a stock trades at its limit price for most of the day (±10% on the main board, including risk-warning "ST" stocks since 6 July 2026; ±20% on ChiNext and STAR), VWAP sits at or near the limit and "beating VWAP" means very little because the order could not move the price either way.
- **T+1.** A VWAP sell can only use shares held from a previous session, and shares bought during the VWAP window cannot be sold in the same window. A buy-and-sell round trip inside one day is not available for stocks.
- **Costs sit outside the benchmark.** Stamp duty is 0.05% of the sale value, paid by the seller only (since 28 August 2023), plus about 0.001% transfer fee and commission. With an illustrative 0.025% commission, the fee-only cost is about 2.6 bp on a buy and 7.6 bp on a sell, before slippage. A fill at exactly VWAP is therefore not break-even for a seller.

## Tick size matters for low-priced stocks

A-share stocks quote on a ¥0.01 tick. For a low-priced stock one tick is a large fraction of the price, which sets a floor under execution cost and makes VWAP slippage of a few basis points mostly a question of tick placement:
| Stock price | One tick as basis points of price |
| --- | --- |
| ¥3 | 33.3 bp |
| ¥5 | 20.0 bp |
| ¥10 | 10.0 bp |
| ¥20 | 5.0 bp |
| ¥50 | 2.0 bp |
| ¥100 | 1.0 bp |
| ¥500 | 0.2 bp |

## VWAP and the other execution benchmarks

| Benchmark | Definition | Question it answers | Main weakness |
| --- | --- | --- | --- |
| VWAP | volume-weighted average of the interval | did I trade at the market's own average? | follows the volume curve; easy to beat when your order is a large share of volume |
| TWAP | equal-weighted average of sampled prices | did I beat a clock-based average? | ignores volume; busy minutes count the same as quiet ones |
| Arrival price | mid when the order reached the desk | what did the order cost versus the decision moment? | includes your own impact and the market drift |
| Close | official closing (auction) price | did I match the mark-to-market price? | easy to manipulate; depends on the closing auction |

## Pitfalls

- Bar-based VWAP built from typical price only approximates trade-level VWAP. Use tick data when the result is used for cost attribution.
- Decide whether opening and closing auctions are included. On A-share markets the 09:15–09:25 call auction and the 14:57–15:00 closing auction can carry significant volume.
- A large order is part of the VWAP it is measured against. Participation above roughly 10–20% of volume makes the benchmark easy to "beat" and less informative; compare with arrival price as well.

## Python reference implementation

Requires numpy, pandas. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/vwap/vwap.py

```python
import numpy as np
import pandas as pd

def vwap(price: pd.Series, volume: pd.Series) -> float:
    """Session VWAP: sum(p * v) / sum(v)."""
    v = volume.astype(float)
    return float((price * v).sum() / v.sum())

def intraday_vwap(bars: pd.DataFrame) -> pd.Series:
    """Running VWAP that resets each trading day.
    bars: DatetimeIndex, columns high, low, close, volume."""
    tp = (bars["high"] + bars["low"] + bars["close"]) / 3.0  # typical price
    pv = tp * bars["volume"]
    day = bars.index.normalize()
    return pv.groupby(day).cumsum() / bars["volume"].groupby(day).cumsum()

def slippage_bps(avg_fill: float, bench_vwap: float, side: int) -> float:
    """Execution cost vs VWAP in basis points. side=+1 buy, -1 sell.
    Positive = worse than VWAP."""
    return side * (avg_fill - bench_vwap) / bench_vwap * 1e4
```

## FAQ

**Is VWAP the same as TWAP?**

No. TWAP weights every time interval equally; VWAP weights by traded volume, so it follows the market's intraday volume curve.

**How do I calculate VWAP step by step?**

Multiply each trade's price by its volume, add those products, and divide by the total volume. On the six prints in the worked example that is 90,390.00 divided by 9,000, or 10.0433. With bar data the typical price (high + low + close)/3 stands in for each print's price, which only approximates trade-level VWAP.

**Does a price above VWAP mean the stock is strong?**

Not by itself. Price above the running VWAP says the average buyer today paid less than the current price. It is a description of the session so far, not a forecast, and it resets every day unless it is anchored to an event.

**Why do intraday VWAP numbers differ between data vendors?**

Vendors differ on whether auction prints are included, whether odd-lot or off-exchange prints count, and whether they use trades or bar approximations. Quote the data source and the convention next to the number.

## Related

- [Order Flow Imbalance (OFI)](https://quantcore-labs.com/glossary/ofi/)
- [Amihud Illiquidity Measure (ILLIQ)](https://quantcore-labs.com/glossary/amihud-illiquidity/)

