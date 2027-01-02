# Head-to-Head: Mechanical vs Claude

Total evaluated trades: 1279
Cost model: 0.170% round-trip (fee 0.055% + slippage 0.030% ×2) + funding; net = gross − cost.
Every expectancy / PF below is the MANAGED trade (50% at T1, BE/+0.3R trail, rest to T2/expiry) — the same definition as unified_backtest (pinned 2026-10-08). win% is the legacy full-position win.

Quality yardstick (2026-10-21, replaced the ≥70% hit-rate bar): **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades**. **profitable%** (share of managed trades that closed green NET of cost) is reported, not gated. [lo–hi] = Wilson 95% CI.

## By source (gross → net of cost)

| source | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF |
|---|---|---|---|---|---|---|
| claude | 299 | 32.1% | **39.8% [34–45]** | -0.123 | **-0.195** | 0.67 |
| mechanical | 54 | 55.6% | **61.1% [48–73]** | +0.011 | **-0.048** | 0.88 |
| shadow | 786 | 48.1% | **57.3% [54–61]** | +0.050 | **+0.009** | 1.02 |
| watch | 140 | 34.3% | **50.7% [42–59]** | -0.091 | **-0.131** | 0.71 |

## WATCH lane — promotion watch (paper-tracked, NOT in the edge book; v2 era only)

Bar to promote a watch signal into the gated EXECUTE book: **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades** (then still needs a manual both-direction/robustness sanity check).

| watch signal | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF | weeks+ | status |
|---|---|---|---|---|---|---|---|---|
| failed_breakout_short | 145 | 64.8% | **73.1% [65–80]** | +0.302 | **+0.283** | 2.12 | 71% | ✅ PROMOTABLE — review for EXECUTE |
| trend_pullback_short | 223 | 52.0% | **61.4% [55–68]** | +0.175 | **+0.144** | 1.43 | 60% | ✅ PROMOTABLE — review for EXECUTE |
| range_reversion_short | 13 | 30.8% | **61.5% [36–82]** | -0.064 | **-0.096** | 0.76 | 57% | building (13/30) |
| liquidity_sweep_long | 251 | 39.4% | **52.2% [46–58]** | -0.075 | **-0.141** | 0.72 | 40% | ✗ below bar |
| rsi_bounce_long | 151 | 42.4% | **47.0% [39–55]** | -0.118 | **-0.141** | 0.65 | 38% | ✗ below bar |
| range_reversion_long | 16 | 31.2% | **31.2% [14–56]** | -0.449 | **-0.576** | 0.29 | 36% | building (16/30) |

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

n=799 v2-scored trades. Pre-fix records are not comparable.

| source | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|
| shadow | 786 | **+0.009** | 1.02 | 60% | 57.3% [54–61] | ✗ below bar |
| watch | 13 | **-0.096** | 0.76 | 57% | 61.5% [36–82] | building (13/30) |

_Forward-sample velocity: 13 surfaced v2 trades in 89 days (1.0/week) → ~17 more weeks to n=30 at this rate._

| source | signal | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|---|
| shadow | liquidity_sweep_long | 251 | **-0.141** | 0.72 | 40% | 52.2% [46–58] | ✗ below bar |
| shadow | trend_pullback_short | 223 | **+0.144** | 1.43 | 60% | 61.4% [55–68] | ✅ PROMOTABLE — review for EXECUTE |
| shadow | rsi_bounce_long | 151 | **-0.141** | 0.65 | 38% | 47.0% [39–55] | ✗ below bar |
| shadow | failed_breakout_short | 145 | **+0.283** | 2.12 | 71% | 73.1% [65–80] | ✅ PROMOTABLE — review for EXECUTE |
| shadow | range_reversion_long | 16 | **-0.576** | 0.29 | 36% | 31.2% [14–56] | building (16/30) |
| watch | range_reversion_short | 13 | **-0.096** | 0.76 | 57% | 61.5% [36–82] | building (13/30) |

## Verdict
**Mechanical LEADS on expectancy** (mechanical +0.011R vs claude -0.123R; n=54/299).
⚠️ CONCENTRATION: mechanical book is one-directional (short-only), 52/54 from a single signal — lead is not yet a broad edge. Do NOT flip PRIMARY_SOURCE until both directions and >1 signal have live data.

## Net-of-cost reality check
- Whole book: gross -0.008R → **net -0.056R** (PF 0.87, n=1279)
- Mechanical: gross +0.011R → **net -0.048R** (n=54)
- Signal-backed: gross -0.025R → **net -0.082R** (n=81) — the only cut that should be near a real net edge
- **VERDICT: NOT DECIDABLE YET (13/30 trades)** — v2-era surfaced book (mechanical + watch; shadow excluded): n=13 trades = 11 independent bets, profitable 61.5% [36–82], net -0.096R, 95% CI of net per bet [-0.52, +0.54]R. Below 30 trades the sign of any lane is noise — including the all-era rows above.