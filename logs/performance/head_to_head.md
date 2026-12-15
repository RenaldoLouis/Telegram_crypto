# Head-to-Head: Mechanical vs Claude

Total evaluated trades: 1164
Cost model: 0.170% round-trip (fee 0.055% + slippage 0.030% ×2) + funding; net = gross − cost.
Every expectancy / PF below is the MANAGED trade (50% at T1, BE/+0.3R trail, rest to T2/expiry) — the same definition as unified_backtest (pinned 2026-10-08). win% is the legacy full-position win.

Quality yardstick (2026-10-21, replaced the ≥70% hit-rate bar): **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades**. **profitable%** (share of managed trades that closed green NET of cost) is reported, not gated. [lo–hi] = Wilson 95% CI.

## By source (gross → net of cost)

| source | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF |
|---|---|---|---|---|---|---|
| claude | 299 | 32.1% | **39.8% [34–45]** | -0.123 | **-0.195** | 0.67 |
| mechanical | 54 | 55.6% | **61.1% [48–73]** | +0.011 | **-0.048** | 0.88 |
| shadow | 674 | 48.2% | **56.4% [53–60]** | +0.043 | **+0.003** | 1.01 |
| watch | 137 | 34.3% | **50.4% [42–59]** | -0.092 | **-0.131** | 0.71 |

## WATCH lane — promotion watch (paper-tracked, NOT in the edge book; v2 era only)

Bar to promote a watch signal into the gated EXECUTE book: **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades** (then still needs a manual both-direction/robustness sanity check).

| watch signal | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF | weeks+ | status |
|---|---|---|---|---|---|---|---|---|
| failed_breakout_short | 123 | 65.0% | **72.4% [64–80]** | +0.322 | **+0.306** | 2.20 | 73% | ✅ PROMOTABLE — review for EXECUTE |
| trend_pullback_short | 204 | 52.9% | **62.7% [56–69]** | +0.200 | **+0.168** | 1.52 | 67% | ✅ PROMOTABLE — review for EXECUTE |
| range_reversion_short | 10 | 30.0% | **60.0% [31–83]** | -0.060 | **-0.083** | 0.80 | 60% | building (10/30) |
| rsi_bounce_long | 122 | 41.8% | **45.9% [37–55]** | -0.164 | **-0.188** | 0.54 | 30% | ✗ below bar |
| liquidity_sweep_long | 214 | 38.3% | **48.1% [42–55]** | -0.128 | **-0.192** | 0.65 | 25% | ✗ below bar |
| range_reversion_long | 11 | 36.4% | **36.4% [15–65]** | -0.349 | **-0.506** | 0.36 | 38% | building (11/30) |

## By signal backing (gross → net of cost)

| backing | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF |
|---|---|---|---|---|---|---|
| discretionary | 272 | 31.2% | **39.3% [34–45]** | -0.125 | **-0.200** | 0.67 |
| signal_backed | 81 | 50.6% | **55.6% [45–66]** | -0.025 | **-0.082** | 0.81 |

## By source × direction

| source | direction | n | win% | expectancy (R) | profit factor |
|---|---|---|---|---|---|
| claude | long | 186 | 29.0% | -0.170 | 0.72 |
| claude | short | 113 | 37.2% | -0.045 | 0.90 |
| mechanical | short | 54 | 55.6% | +0.011 | 1.03 |

## Mechanical by signal

| signal | n | win% | **profitable%** | expectancy (R) | **net exp (R)** | profit factor |
|---|---|---|---|---|---|---|
| trend_pullback_short | 52 | 55.8% | **61.5% [48–74]** | +0.014 | **-0.038** | 1.04 |
| rsi_rejection_short | 2 | 50.0% | **50.0%** | -0.055 | **-0.299** | 0.89 |

## Eval engine v2 era (post-fix book — the one the quality yardstick is judged on)

n=684 v2-scored trades. Pre-fix records are not comparable.

| source | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|
| shadow | 674 | **+0.003** | 1.01 | 58% | 56.4% [53–60] | ✗ below bar |
| watch | 10 | **-0.083** | 0.80 | 60% | 60.0% [31–83] | building (10/30) |

_Forward-sample velocity: 10 surfaced v2 trades in 71 days (1.0/week) → ~20 more weeks to n=30 at this rate._

| source | signal | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|---|
| shadow | liquidity_sweep_long | 214 | **-0.192** | 0.65 | 25% | 48.1% [42–55] | ✗ below bar |
| shadow | trend_pullback_short | 204 | **+0.168** | 1.52 | 67% | 62.7% [56–69] | ✅ PROMOTABLE — review for EXECUTE |
| shadow | failed_breakout_short | 123 | **+0.306** | 2.20 | 73% | 72.4% [64–80] | ✅ PROMOTABLE — review for EXECUTE |
| shadow | rsi_bounce_long | 122 | **-0.188** | 0.54 | 30% | 45.9% [37–55] | ✗ below bar |
| shadow | range_reversion_long | 11 | **-0.506** | 0.36 | 38% | 36.4% [15–65] | building (11/30) |
| watch | range_reversion_short | 10 | **-0.083** | 0.80 | 60% | 60.0% [31–83] | building (10/30) |

## Verdict
**Mechanical LEADS on expectancy** (mechanical +0.011R vs claude -0.123R; n=54/299).
⚠️ CONCENTRATION: mechanical book is one-directional (short-only), 52/54 from a single signal — lead is not yet a broad edge. Do NOT flip PRIMARY_SOURCE until both directions and >1 signal have live data.

## Net-of-cost reality check
- Whole book: gross -0.017R → **net -0.066R** (PF 0.86, n=1164)
- Mechanical: gross +0.011R → **net -0.048R** (n=54)
- Signal-backed: gross -0.025R → **net -0.082R** (n=81) — the only cut that should be near a real net edge
- **VERDICT: NOT DECIDABLE YET (10/30 trades)** — v2-era surfaced book (mechanical + watch; shadow excluded): n=10 trades = 9 independent bets, profitable 60.0% [31–83], net -0.083R, 95% CI of net per bet [-0.65, +0.69]R. Below 30 trades the sign of any lane is noise — including the all-era rows above.