# Paper tournament — tournament_v1 (2026-12-14 15:02 UTC)

Pre-registration: `logs/backtest_reports/prereg_tournament_20261026.md` · rules_hash `ce6337a4bd97ea7c` · paper only, no orders.

**Bar:** Stage 1 (2026-11-02 → 2027-01-31): an entrant whose drawdown passes 15% is out; at the end at most 2 entrants with net > 0 and a Sharpe above every random control go on. Stage 2 (2027-02-01 → 2027-08-01, fresh data): PASS = daily mean > 0 by a one-sided t-test, Holm at 5% across the picks; drawdown > 15% = FAIL. A PASS is not an order to trade real money.

Week = Mon–Sun ending 2026-12-13. Entrants and controls are at 10% volatility; per-trade lanes are % of the account at 0.5% risk per trade, by signal week, and fill in as 2-day windows close. Sharpe shows after 8 weeks. The leader is not a winner: selection 2027-02-01, confirmation to 2027-08-01.

| lane | role | week | since 11-02 | max DD | Sharpe | weeks green | status |
|---|---|---|---|---|---|---|---|
| 28-day momentum | entrant | +0.45% | +10.81% | 8.38% | — | 5/6 | stage 1 · week 6/13 |
| new-listing short, BTC-hedged | entrant | -0.39% | -2.35% | 4.06% | — | 1/6 | stage 1 · week 6/13 |
| BTC trend, long only | entrant | +0.00% | +0.00% | 0.00% | — | 0/6 | stage 1 · week 6/13 |
| funding carry 7d | entrant | -3.45% | -9.72% | 14.79% | — | 1/6 | stage 1 · week 6/13 |
| random control 1 | control | +2.35% | -3.52% | 8.04% | — | 4/6 | control |
| random control 2 | control | -2.16% | -7.16% | 7.16% | — | 0/6 | control |
| random control 3 | control | +0.51% | -6.12% | 7.91% | — | 2/6 | control |
| paper #3 blend | own clock | -1.76% | -1.22% | 3.70% | — | 2/6 | RUNNING |
| paper #2 momentum k56 | own clock | +7.44% | +35.57% | 0.00% | — | 6/6 | 10/26 weeks |
| paper #2 momentum k91 | own clock | +0.02% | +19.42% | 0.00% | — | 6/6 | 10/26 weeks |
| daily book | own clock | +0.41% | +7.93% | 0.79% | — | 5/6 | 132 trades scored |
| checklist ≥ 5 | own clock | +0.31% | +4.30% | 0.53% | — | 5/6 | 71/30 scored |