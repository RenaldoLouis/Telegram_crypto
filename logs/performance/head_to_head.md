# Head-to-Head: Mechanical vs Claude

Total evaluated trades: 1095
Cost model: 0.170% round-trip (fee 0.055% + slippage 0.030% ×2) + funding; net = gross − cost.
Every expectancy / PF below is the MANAGED trade (50% at T1, BE/+0.3R trail, rest to T2/expiry) — the same definition as unified_backtest (pinned 2026-10-08). win% is the legacy full-position win.

Quality yardstick (2026-10-21, replaced the ≥70% hit-rate bar): **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades**. **profitable%** (share of managed trades that closed green NET of cost) is reported, not gated. [lo–hi] = Wilson 95% CI.

## By source (gross → net of cost)

| source | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF |
|---|---|---|---|---|---|---|
| claude | 299 | 32.1% | **39.8% [34–45]** | -0.123 | **-0.195** | 0.67 |
| mechanical | 54 | 55.6% | **61.1% [48–73]** | +0.011 | **-0.048** | 0.88 |
| shadow | 607 | 47.8% | **56.0% [52–60]** | +0.040 | **-0.001** | 1.00 |
| watch | 135 | 34.8% | **50.4% [42–59]** | -0.086 | **-0.125** | 0.72 |

## WATCH lane — promotion watch (paper-tracked, NOT in the edge book; v2 era only)

Bar to promote a watch signal into the gated EXECUTE book: **net exp > 0 · net PF ≥ 1.3 · ≥ 55% of weeks green · over ≥ 30 trades** (then still needs a manual both-direction/robustness sanity check).

| watch signal | n | win% | **profitable%** | gross exp (R) | **net exp (R)** | net PF | weeks+ | status |
|---|---|---|---|---|---|---|---|---|
| failed_breakout_short | 111 | 64.0% | **70.3% [61–78]** | +0.300 | **+0.283** | 2.03 | 70% | ✅ PROMOTABLE — review for EXECUTE |
| trend_pullback_short | 185 | 51.4% | **62.2% [55–69]** | +0.180 | **+0.148** | 1.44 | 54% | ✗ below bar |
| range_reversion_short | 8 | 37.5% | **62.5% [31–86]** | +0.045 | **+0.022** | 1.06 | 75% | building (8/30) |
| liquidity_sweep_long | 186 | 38.7% | **48.4% [41–56]** | -0.109 | **-0.176** | 0.68 | 36% | ✗ below bar |
| rsi_bounce_long | 115 | 41.7% | **46.1% [37–55]** | -0.167 | **-0.191** | 0.54 | 22% | ✗ below bar |
| range_reversion_long | 10 | 40.0% | **40.0% [17–69]** | -0.284 | **-0.453** | 0.41 | 43% | building (10/30) |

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

n=615 v2-scored trades. Pre-fix records are not comparable.

| source | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|
| shadow | 607 | **-0.001** | 1.00 | 64% | 56.0% [52–60] | ✗ below bar |
| watch | 8 | **+0.022** | 1.06 | 75% | 62.5% [31–86] | building (8/30) |

_Forward-sample velocity: 8 surfaced v2 trades in 59 days (1.0/week) → ~23 more weeks to n=30 at this rate._

| source | signal | n | **net exp (R)** | net PF | weeks+ | profitable% | status vs bar |
|---|---|---|---|---|---|---|---|
| shadow | liquidity_sweep_long | 186 | **-0.176** | 0.68 | 36% | 48.4% [41–56] | ✗ below bar |
| shadow | trend_pullback_short | 185 | **+0.148** | 1.44 | 54% | 62.2% [55–69] | ✗ below bar |
| shadow | rsi_bounce_long | 115 | **-0.191** | 0.54 | 22% | 46.1% [37–55] | ✗ below bar |
| shadow | failed_breakout_short | 111 | **+0.283** | 2.03 | 70% | 70.3% [61–78] | ✅ PROMOTABLE — review for EXECUTE |
| shadow | range_reversion_long | 10 | **-0.453** | 0.41 | 43% | 40.0% [17–69] | building (10/30) |
| watch | range_reversion_short | 8 | **+0.022** | 1.06 | 75% | 62.5% [31–86] | building (8/30) |

## Verdict
**Mechanical LEADS on expectancy** (mechanical +0.011R vs claude -0.123R; n=54/299).
⚠️ CONCENTRATION: mechanical book is one-directional (short-only), 52/54 from a single signal — lead is not yet a broad edge. Do NOT flip PRIMARY_SOURCE until both directions and >1 signal have live data.

## Net-of-cost reality check
- Whole book: gross -0.021R → **net -0.072R** (PF 0.85, n=1095)
- Mechanical: gross +0.011R → **net -0.048R** (n=54)
- Signal-backed: gross -0.025R → **net -0.082R** (n=81) — the only cut that should be near a real net edge
- **VERDICT: NOT DECIDABLE YET (8/30 trades)** — v2-era surfaced book (mechanical + watch; shadow excluded): n=8 trades = 7 independent bets, profitable 62.5% [31–86], net +0.022R, 95% CI of net per bet [-0.65, +1.00]R. Below 30 trades the sign of any lane is noise — including the all-era rows above.