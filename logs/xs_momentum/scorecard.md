# XS momentum ex-carry — forward paper scorecard

## Pre-registered bar

> At n = 26 scored weeks per book: net Sharpe >= 1.0 AND max drawdown <= 20% AND >= 55% weeks positive -> PASS (eligible for small real capital, user decision); net Sharpe < 0.5 -> FAIL (retire); anything between -> extend to n = 52 under the same bar. Kill rule at any n: max drawdown > 25% -> KILLED (retire). The rule set is frozen (rules_hash); any change restarts the clock.

rules_hash `3d7e0eb5d26a0b61` · version `xs_mom_ex_carry_v2.1` · updated 2026-12-21T10:56:27.372969+00:00

## k56 — **BUILDING (11/26)**

| n weeks | cumulative net | ann. Sharpe | max DD | % weeks + | avg turnover | avg funding/wk |
|---|---|---|---|---|---|---|
| 11 | +25.99% | 2.70 | +10.8% | +73% | 0.55 | +0.25% |

**Last 4 weeks**

| week | names | gross | cost | funding | net | flags |
|---|---|---|---|---|---|---|
| 2026-11-23 | 8 | +14.48% | -0.04% | -0.09% | +14.35% | 0 |
| 2026-11-30 | 8 | +1.44% | -0.04% | +0.43% | +1.83% | 0 |
| 2026-12-07 | 10 | +7.04% | -0.05% | +0.45% | +7.44% | 0 |
| 2026-12-14 | 6 | -3.54% | -0.05% | +0.58% | -3.01% | 0 |

## k91 — **BUILDING (11/26)**

| n weeks | cumulative net | ann. Sharpe | max DD | % weeks + | avg turnover | avg funding/wk |
|---|---|---|---|---|---|---|
| 11 | +11.19% | 1.43 | +9.1% | +82% | 0.53 | +0.28% |

**Last 4 weeks**

| week | names | gross | cost | funding | net | flags |
|---|---|---|---|---|---|---|
| 2026-11-23 | 8 | +14.04% | -0.03% | -0.09% | +13.91% | 0 |
| 2026-11-30 | 8 | +1.54% | -0.03% | +0.47% | +1.97% | 0 |
| 2026-12-07 | 10 | -0.45% | -0.04% | +0.51% | +0.02% | 0 |
| 2026-12-14 | 6 | -5.34% | -0.06% | +0.59% | -4.82% | 0 |

_Paper test. Net = Σ w·(close/close − 1) − (0.055% + 0.03%)·turnover + funding received − funding paid. No orders are placed by this project._
