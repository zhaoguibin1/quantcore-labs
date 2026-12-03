# Almgren-Chriss Optimal Execution Trajectory

> A deterministic schedule that liquidates a position by a fixed horizon, trading off temporary market impact against the variance of the remaining inventory. This page uses the continuous-time trajectory with permanent impact set to zero.
> URL: https://quantcore-labs.com/glossary/almgren-chriss/

Category: Execution & Market Impact. Term ID: `almgren-chriss`.

## Definition

Almgren and Chriss (2000) choose a trading path that finishes a position by time T. Trading faster pays more temporary impact and less price risk, because the inventory is held for less time. The risk aversion λ sets that tradeoff. With linear temporary impact, no permanent impact, and arithmetic Brownian motion, the inventory that remains at time t is a hyperbolic sine of the time left. The path is a plan computed from volatility, impact and risk aversion. It is not a guarantee of the cost, and it is not an order.

## Formula

```
Inventory remaining (permanent impact taken as 0):

  x(t) = X · sinh(κ (T − t)) / sinh(κ T)
  κ = sqrt(λ σ² / η)

X     initial position (signed)
η     temporary-impact coefficient (cost ∝ η · speed² in the standard linear model)
σ     absolute price volatility
λ     risk aversion on inventory variance
T     horizon

As λ → 0 (or σ → 0), κ → 0 and x(t) → X · (T − t) / T, a straight line.
Trades are the decreases of x. x(0) = X and x(T) = 0.
```

## What the shape means

- Low risk aversion gives a near-linear liquidation: equal amounts of inventory per unit time, close to a [TWAP](https://quantcore-labs.com/glossary/twap/) schedule in trade time.
- High risk aversion sells (or buys) more at the start, because holding the inventory is what the objective penalises. The temporary-impact bill is accepted in exchange for less variance.
- The cost the path is balancing is the same object as [implementation shortfall](https://quantcore-labs.com/glossary/implementation-shortfall/): impact paid now versus the risk of still being in the position later.

## Worked example: cost versus risk

Sell 100,000 shares of a ¥10 stock (¥1,000,000 notional) within one trading day, T = 1. Assumed inputs: price volatility σ = ¥0.25 per √day (2.5% daily), temporary-impact coefficient η = 10⁻⁷ (¥ of price concession per share, per share traded per day), permanent impact zero as on the page. The straight-line schedule (κ = 0) sells 100,000/1 = 100,000 shares a day evenly; its expected temporary-impact cost is ηX²/T = 1,000, and the standard deviation of the cost from the unsold inventory moving is σX√(T/3) = 14,434. Raising the risk aversion λ raises κ = √(λσ²/η), front-loads the schedule, and trades expected cost for less variance:
| κT | λ | Impact cost (¥) | (bp of notional) | Std dev of cost (¥) | (bp) | Share sold in the first quarter of the day |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1,000 | 10.0 | 14,434 | 144.3 | 25% |
| 1 | 1.6e-06 | 1,019 | 10.2 | 13,567 | 135.7 | 30% |
| 2 | 6.4e-06 | 1,189 | 11.9 | 11,761 | 117.6 | 41% |
| 4 | 2.56e-05 | 2,012 | 20.1 | 8,818 | 88.2 | 63% |
| 8 | 0.000102 | 4,000 | 40.0 | 6,250 | 62.5 | 86% |
Cost grows and risk falls as κT rises. At κT = 4 the expected cost is 2.0× the straight line and the standard deviation is 0.61× as large. All numbers come from the page's `almgren_chriss_trajectory` on a fine time grid; η and σ are assumptions, so use these as shape, not as a forecast of your own costs.

## Rounding the schedule to 100-share lots

Main-board and ChiNext buy orders are multiples of 100 shares (a lot), and STAR orders have a 200-share minimum with 1-share increments; the page's trajectory returns fractional shares. Ten equal time slices at κT = 4, rounded to lots with the remainder in the last slice:
| Slice | Exact shares | Lots (rounded to 100) |
| --- | --- | --- |
| 1 | 32,996 | 33,000 |
| 2 | 22,131 | 22,100 |
| 3 | 14,855 | 14,900 |
| 4 | 9,988 | 10,000 |
| 5 | 6,740 | 6,700 |
| 6 | 4,585 | 4,600 |
| 7 | 3,174 | 3,200 |
| 8 | 2,277 | 2,300 |
| 9 | 1,749 | 1,700 |
| 10 | 1,505 | 1,500 |
The rounding error is at most 50 shares per slice (the last slice absorbs the remainder), which is small against the impact scale here but matters for small orders. A holding below 100 shares can only be sold, in a single order.

## A-share notes

- **Stamp duty is path-independent.** 0.05% of the sale value (since 28 August 2023, charged on the seller only) depends on how many shares are sold and at what price, not on the schedule, so it shifts the expected cost by a level but does not move the optimal trajectory of the model.
- **T+1.** A sell program can only liquidate inventory that was bought before today. Shares bought during the day cannot be sold back inside the same horizon, so an intraday "round trip" to reduce risk is not available, and the model's assumption of free two-way trading within the horizon fails.
- **Limits.** If a stock is limit-up a buy schedule may not fill at all, and if limit-down a sell may not fill; the trajectory assumes the price can always be traded, which is not true at the ±10% (main board) or ±20% (ChiNext and STAR) limits.
- **Sessions.** The day is two continuous sessions (09:30–11:30 and 13:00–15:00) with a lunch break and call auctions at the open and close; slice the schedule in trading minutes, not wall-clock time.

## Execution schedules compared

| Schedule | Shape | Strength | Limitation |
| --- | --- | --- | --- |
| TWAP / straight line | equal slices over time | lowest expected impact for the same horizon in this model | carries the most price risk |
| Almgren-Chriss (κ > 0) | front-loaded by risk aversion | trades off cost and variance explicitly | needs η, σ and λ; assumes linear impact |
| VWAP schedule | follows the volume profile | matches the benchmark | not the cost-and-risk optimum |
| Participation rate | fixed share of market volume | adapts to realised volume | finish time is not fixed |

## Pitfalls

- **This is the no-permanent-impact slice of the model.** The 2000 paper also has a permanent impact coefficient. It shifts the expected cost but, in their framework, not the optimal trajectory. Do not quote this κ as the full model if you have estimated a permanent term and intend to use a different objective.
- **σ, η and λ have to share units.** σ is absolute price volatility per unit time if the impact is in price, not in return. A return volatility plugged in beside a price impact produces a nonsense κ.
- **The path is open-loop.** It does not react to volume, spread or a signal. A [participation](https://quantcore-labs.com/glossary/participation-rate/) schedule does the opposite: it reacts to volume and does not promise a finish time.
- **Sinh overflows for large κT.** The implementation uses a ratio of exponentials and switches to the straight line when κT is tiny.

## Python reference implementation

Requires numpy. Tested before publication and re-executed with assertions on every rebuild. MIT licensed. Raw file: https://quantcore-labs.com/glossary/almgren-chriss/almgren-chriss.py

```python
import numpy as np

def almgren_chriss_trajectory(X, T, n, sigma, eta, risk_aversion):
    """Inventory remaining on n equal steps from 0 to T, including both endpoints.

    Permanent impact is taken as zero. risk_aversion = 0 (or sigma = 0) returns
    the straight-line schedule. X may be signed.
    """
    if T <= 0 or int(n) < 1:
        raise ValueError("T must be positive and n at least 1")
    if eta <= 0 or sigma < 0 or risk_aversion < 0:
        raise ValueError("eta must be positive; sigma and risk_aversion non-negative")
    t = np.linspace(0.0, float(T), int(n) + 1)
    if risk_aversion == 0 or sigma == 0:
        return X * (T - t) / T
    kappa = np.sqrt(risk_aversion * sigma ** 2 / eta)
    if kappa * T < 1e-8:
        return X * (T - t) / T
    # sinh(κ(T-t)) / sinh(κT) = exp(a-b) * (1 - exp(-2a)) / (1 - exp(-2b))
    a = kappa * (T - t)
    b = kappa * T
    ratio = np.exp(a - b) * (1.0 - np.exp(-2.0 * a)) / (1.0 - np.exp(-2.0 * b))
    return X * ratio
```

## FAQ

**Why is the zero-risk path a straight line?**

With no penalty on inventory variance, the objective only punishes trading speed, and the cheapest way to finish by T with linear temporary impact is to trade at a constant speed. Any front-loading would pay more impact without a benefit the objective recognises.

**Does the trajectory include permanent impact?**

No. κ above uses temporary impact η only. In the original linear model, adding permanent impact changes expected cost and does not change this particular trajectory. If your impact model is not that one, do not reuse the path unchanged.

**What are the units of eta and sigma in the Almgren-Chriss trajectory?**

σ is in price units per square root of the time unit and η in price units per share per (shares per time unit), with T in the same time unit. If T is in days then σ is the daily absolute price volatility (for a ¥10 stock with 2.5% daily volatility, ¥0.25) and η is per day. Mixing minutes and days is the most common source of an absurd κ.

**Does stamp duty change the optimal Almgren-Chriss schedule?**

Not in the standard model: stamp duty is proportional to the sale value and independent of how the sale is split in time, so it adds the same amount to every schedule.

**How does T+1 affect an execution schedule in A-shares?**

You can only sell shares you held at the start of the day, and shares you buy cannot be sold again until the next session. Intraday schedules therefore apply to one-directional programs (a sale of existing inventory or a buy you are happy to hold overnight), not to round trips.

## Use it in a calculator

- [A-Share Trading Cost Calculator](https://quantcore-labs.com/tools/a-share-costs/)
- [Strategy Capacity Calculator](https://quantcore-labs.com/tools/capacity/)

## Related

- [Implementation Shortfall](https://quantcore-labs.com/glossary/implementation-shortfall/)
- [Participation Rate (Percent of Volume)](https://quantcore-labs.com/glossary/participation-rate/)
- [Time-Weighted Average Price (TWAP)](https://quantcore-labs.com/glossary/twap/)

