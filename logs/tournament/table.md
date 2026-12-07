# Paper tournament — tournament_v1 (2026-12-07 12:08 UTC)

Pre-registration: `logs/backtest_reports/prereg_tournament_20261026.md` · rules_hash `ce6337a4bd97ea7c` · paper only, no orders.

**Bar:** Stage 1 (2026-11-02 → 2027-01-31): an entrant whose drawdown passes 15% is out; at the end at most 2 entrants with net > 0 and a Sharpe above every random control go on. Stage 2 (2027-02-01 → 2027-08-01, fresh data): PASS = daily mean > 0 by a one-sided t-test, Holm at 5% across the picks; drawdown > 15% = FAIL. A PASS is not an order to trade real money.

Week = Mon–Sun ending 2026-12-06. Entrants and controls are at 10% volatility; per-trade lanes are % of the account at 0.5% risk per trade, by signal week, and fill in as 2-day windows close. Sharpe shows after 8 weeks. The leader is not a winner: selection 2027-02-01, confirmation to 2027-08-01.

| lane | role | week | since 11-02 | max DD | Sharpe | weeks green | status |
|---|---|---|---|---|---|---|---|
| 28-day momentum | entrant | +3.73% | +10.36% | 8.38% | — | 4/5 | stage 1 · week 5/13 |
| new-listing short, BTC-hedged | entrant | -0.89% | -1.97% | 3.61% | — | 1/5 | stage 1 · week 5/13 |
| BTC trend, long only | entrant | +0.00% | +0.00% | 0.00% | — | 0/5 | stage 1 · week 5/13 |
| funding carry 7d | entrant | -2.21% | -6.27% | 12.57% | — | 1/5 | stage 1 · week 5/13 |
| random control 1 | control | +1.00% | -5.87% | 8.04% | — | 3/5 | control |
| random control 2 | control | -1.24% | -5.00% | 5.91% | — | 0/5 | control |
| random control 3 | control | -3.27% | -6.64% | 7.91% | — | 1/5 | control |
| paper #3 blend | own clock | +0.35% | +0.53% | 3.09% | — | 2/5 | RUNNING |
| paper #2 momentum k56 | own clock | +1.83% | +28.13% | 0.00% | — | 5/5 | 9/26 weeks |
| paper #2 momentum k91 | own clock | +1.97% | +19.40% | 0.00% | — | 5/5 | 9/26 weeks |
| daily book | own clock | +1.97% | +7.34% | 0.79% | — | 4/5 | 118 trades scored |
| checklist ≥ 5 | own clock | +0.13% | +3.80% | 0.53% | — | 4/5 | 65/30 scored |