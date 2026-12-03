# Kyle's Lambda

> The slope of price changes on signed order flow. A larger lambda means the same signed volume moves the price more, which is the usual reduced-form reading of a less liquid market.
> URL: https://quantcore-labs.com/glossary/kyles-lambda/

Category: Market Microstructure & Order Flow. Term ID: `kyles-lambda`.

## Definition

In Kyle's 1985 model, competitive market makers set price impact so that the price is the conditional expectation of value given the net order flow. The impact coefficient is lambda. Empirically, lambda is estimated as the OLS slope of a price change on signed volume over a chosen interval. The intercept absorbs drift. This page is that regression, not a maximum-likelihood estimate of the structural model.

## Formula

```
ΔP_t = α + λ · SignedVolume_t + ε_t

λ = Cov(ΔP, SignedVolume) / Var(SignedVolume)

SignedVolume > 0 means net buying. The sign convention has to match ΔP:
a buy-driven uptick is positive volume with a positive price change.
Units of λ are price per unit of volume.
```

## What the slope is used for

- Comparing liquidity across names or across time: a higher λ is more impact per unit of signed volume. Scale volume before comparing a high-priced name with a low-priced one, or work in returns and turnover instead of raw price and shares.
- As a cost input. A parent order of signed size Q has an impact term on the order of λ·Q in this linear model, before temporary spread and fees. That is a sketch, not a cost forecast.
- Related tape measures: [VPIN](https://quantcore-labs.com/glossary/vpin/) (volume imbalance), [OFI](https://quantcore-labs.com/glossary/ofi/) (quote updates) and [Amihud](https://quantcore-labs.com/glossary/amihud-illiquidity/) (daily |return| over value).

## Worked example

Eight intervals. Signed volume is buy volume minus sell volume in shares; ΔP is the change in the mid price in yuan over the same interval.
| Interval | Signed volume | ΔP (¥) | Volume − mean | ΔP − mean | Product | Volume deviation² |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | +2,000 | +0.012 | +1,437.5 | +0.0081 | 11.6797 | 2,066,406 |
| 2 | −1,500 | −0.007 | −2,062.5 | −0.0109 | 22.4297 | 4,253,906 |
| 3 | +3,000 | +0.016 | +2,437.5 | +0.0121 | 29.5547 | 5,941,406 |
| 4 | −500 | −0.001 | −1,062.5 | −0.0049 | 5.1797 | 1,128,906 |
| 5 | +1,000 | +0.006 | +437.5 | +0.0021 | 0.9297 | 191,406 |
| 6 | −2,500 | −0.011 | −3,062.5 | −0.0149 | 45.5547 | 9,378,906 |
| 7 | +4,000 | +0.020 | +3,437.5 | +0.0161 | 55.4297 | 11,816,406 |
| 8 | −1,000 | −0.004 | −1,562.5 | −0.0079 | 12.3047 | 2,441,406 |
- Mean signed volume = 562.5 shares; mean ΔP = 0.00387 yuan.
- Σ (volume − mean)(ΔP − mean) = 183.0625; Σ (volume − mean)² = 37,218,750.
- **λ = 183.0625 / 37,218,750 = 4.919e-06 yuan per share** (about ¥0.0049 per 1,000 shares of net buying).
In this linear sketch a net buy of 5,000 shares moves the price by about λ × 5,000 = ¥0.0246, or 25 bp on a ¥10 stock (about 2.5 ticks), before spread and fees. The sample only covers flows up to 4,000 shares per interval, so scaling much beyond that is extrapolation. It is a sketch of cost under a linear model, not a forecast.

## The structural coefficient

In Kyle's one-period model the informed trader's optimal order is x = (σ_u/σ_v)·v, the market maker sees total flow y = x + u, and the competitive price is E[v | y] = λ·y with the structural coefficient
**λ = ½ · σ_v / σ_u**
where σ_v is the standard deviation of the fundamental value and σ_u the standard deviation of noise-trader flow. With σ_v = ¥2 and σ_u = 100,000 shares the formula gives λ = 1.0e-05 yuan per share. Simulating 200,000 auctions and running the page's regression of the price on y returns 1.00e-05, and regressing the true value v on y gives 1.00e-05, both matching to the printed precision. Doubling the noise-trader volume halves λ: more uninformed flow means less impact per share.

## Trade-sign errors shrink the slope

Trade-sign errors bias the slope towards zero. A synthetic stream of 50,000 intervals with a true λ of 4.0e-06 yuan per share, where a fraction of the signed volumes has its sign flipped at random:
| Share of signs flipped | Estimated λ | Estimate / true | 1 − 2 × share |
| --- | --- | --- | --- |
| 0% | 4.01e-06 | 1.00 | 1.00 |
| 10% | 3.23e-06 | 0.81 | 0.80 |
| 20% | 2.36e-06 | 0.59 | 0.60 |
| 30% | 1.52e-06 | 0.38 | 0.40 |
The last column is the textbook attenuation factor for symmetric random misclassification. A 20% error rate removes about 40% of the measured impact. A trade-sign rule applied to quote data (see the as-of join page) is an estimate of the flag, so a lambda built on it tends to understate the true slope.

## The sampling interval changes the answer

Impact decays, so λ depends on the interval it is measured over. A synthetic tape of 600,000 one-second intervals where each second's signed volume has a permanent impact of 2e-06 per share and a temporary impact of 6e-06 per share that disappears the next second. The slope measured on bins of different length:
| Bin length | Measured λ | Permanent + temporary / bin length |
| --- | --- | --- |
| 1 s | 8.01e-06 | 8.00e-06 |
| 5 s | 3.20e-06 | 3.20e-06 |
| 30 s | 2.19e-06 | 2.20e-06 |
| 60 s | 2.10e-06 | 2.10e-06 |
| 300 s | 2.02e-06 | 2.02e-06 |
The measured slope falls towards the permanent part as the bin lengthens, because only the last second of a bin still carries the temporary component. Compare lambdas across stocks only at the same bin length, and say which bin length was used.

## A-share notes

- **Where the trade sign comes from.** Use the exchange or vendor trade flag when your tick-by-tick data has one; otherwise a quote rule or tick rule on the 3-second Level-2 snapshots common in A-share feeds. Snapshots hide intermediate trades and misclassify, and the table above shows the attenuation that follows.
- **Call auctions.** The opening call (09:15–09:25) and closing call (14:57–15:00) produce single-price matches with no aggressor, so exclude them from a continuous-trading lambda or estimate them separately.
- **Price limits and locked stocks.** A stock locked at ±10% (main board; risk-warning "ST" stocks moved from ±5% to ±10% on 6 July 2026) or ±20% (ChiNext, STAR) shows large signed volume with no price change, which drags the slope towards zero. Drop limit-locked intervals.
- **Tick size.** The ¥0.01 tick is 10 bp of a ¥10 stock and 20 bp of a ¥5 stock, so short-interval price changes are mostly zero or one tick for low-priced stocks. Use the mid price and wider bins, or work in returns and turnover.
- **Units across stocks.** λ is yuan per share. Divide by price and multiply by a standard order size, or regress returns on signed turnover (yuan), before comparing a ¥5 stock with a ¥500 stock.

## Kyle's lambda next to other liquidity measures

| Measure | Core quantity | Data needed | Reads as |
| --- | --- | --- | --- |
| Kyle's lambda | price change on signed volume | tick trades with a sign | impact per share of net flow |
| Amihud ILLIQ | absolute return per yuan traded | daily returns and turnover | impact per yuan of any volume |
| VPIN | volume-bucket imbalance | signed volume in equal-volume buckets | how one-sided recent flow was |
| Order flow imbalance (OFI) | changes at the best quotes | level-1 quotes and sizes | pressure at the top of the book |

## Pitfalls

- **Trade signs.** A wrong aggressor flag flips the slope's sign. Quote-rule labels from an [as-of join](https://quantcore-labs.com/code/polars-asof-join-quotes/) are an estimate of the sign, not the exchange flag.
- **Horizon.** Lambda on one-second bins and lambda on daily bins are different parameters. Impact decays; a longer bin lets some of it come back and the slope falls.
- **Endogeneity.** Signed volume and the price change are determined together. OLS is the reduced form people report. It is not, by itself, the structural Kyle lambda.
- **Zero flow variance.** A window with no variation in signed volume has no slope. The function raises rather than returning a silent NaN from a degenerate fit.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/kyles-lambda/kyles-lambda.py

```python
import numpy as np

def kyles_lambda(price_changes, signed_volume) -> float:
    """OLS slope of price changes on signed volume, with an intercept."""
    x = np.asarray(signed_volume, dtype=float)
    y = np.asarray(price_changes, dtype=float)
    if x.shape != y.shape or x.ndim != 1 or x.size < 2:
        raise ValueError("need at least two aligned observations")
    xc = x - x.mean()
    var = float(xc @ xc)
    if var <= 0:
        raise ValueError("signed volume has zero variance")
    yc = y - y.mean()
    return float((xc @ yc) / var)
```

## FAQ

**Why include an intercept?**

The price can drift over the sample for reasons other than the signed flow in the regression. Without an intercept, that drift is forced into the slope. OLS with an intercept is also what np.polyfit of degree 1 estimates.

**Can lambda be negative?**

In the model, no: informed buying pushes the price up. In a sample, yes, if the signs are noisy or the window is short. A negative estimate is a warning about the regression, not a negative liquidity.

**How do I estimate Kyle's lambda in Python?**

Take a series of price changes and signed volumes over the same intervals and regress the first on the second with an intercept. The slope is lambda. The page's kyles_lambda(price_changes, signed_volume) does exactly that; np.polyfit(signed_volume, price_changes, 1)[0] gives the same number.

**What is the structural formula for Kyle's lambda?**

In Kyle's 1985 one-period model, lambda equals half the ratio of the standard deviation of the fundamental value to the standard deviation of noise-trader volume. With σ_v = 2 yuan and σ_u = 100,000 shares that is 1e-05 yuan per share, and a regression of the price on total flow in simulated auctions recovers it.

**Why does my estimated lambda change with the sampling interval?**

Because part of the price impact is temporary. In the simulation above, the measured slope fell from about 8e-06 on one-second bins to about 2e-06 on five-minute bins, approaching the permanent impact.

## Related

- [Volume-Synchronized Probability of Informed Trading (VPIN)](https://quantcore-labs.com/glossary/vpin/)
- [Order Flow Imbalance (OFI)](https://quantcore-labs.com/glossary/ofi/)
- [Amihud Illiquidity Measure (ILLIQ)](https://quantcore-labs.com/glossary/amihud-illiquidity/)
- [Attach the Prevailing Quote to Each Trade](https://quantcore-labs.com/code/polars-asof-join-quotes/)

