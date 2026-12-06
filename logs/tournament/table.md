# Paper tournament — tournament_v1 (2026-12-06 08:18 UTC)

Pre-registration: `logs/backtest_reports/prereg_tournament_20261026.md` · rules_hash `ce6337a4bd97ea7c` · paper only, no orders.

**Bar:** Stage 1 (2026-11-02 → 2027-01-31): an entrant whose drawdown passes 15% is out; at the end at most 2 entrants with net > 0 and a Sharpe above every random control go on. Stage 2 (2027-02-01 → 2027-08-01, fresh data): PASS = daily mean > 0 by a one-sided t-test, Holm at 5% across the picks; drawdown > 15% = FAIL. A PASS is not an order to trade real money.

Week = Mon–Sun ending 2026-11-29. Entrants and controls are at 10% volatility; per-trade lanes are % of the account at 0.5% risk per trade, by signal week, and fill in as 2-day windows close. Sharpe shows after 8 weeks. The leader is not a winner: selection 2027-02-01, confirmation to 2027-08-01.

| lane | role | week | since 11-02 | max DD | Sharpe | weeks green | status |
|---|---|---|---|---|---|---|---|
| 28-day momentum | entrant | +4.81% | +6.63% | 8.38% | — | 3/4 | stage 1 · week 5/13 |
| new-listing short, BTC-hedged | entrant | -0.75% | -1.07% | 2.74% | — | 1/4 | stage 1 · week 5/13 |
| BTC trend, long only | entrant | +0.00% | +0.00% | 0.00% | — | 0/4 | stage 1 · week 5/13 |
| funding carry 7d | entrant | -6.58% | -4.06% | 9.13% | — | 1/4 | stage 1 · week 5/13 |
| random control 1 | control | -0.49% | -6.86% | 8.04% | — | 2/4 | control |
| random control 2 | control | -0.62% | -3.76% | 3.76% | — | 0/4 | control |
| random control 3 | control | -2.66% | -3.37% | 3.40% | — | 1/4 | control |
| paper #3 blend | own clock | -1.29% | +0.18% | 2.05% | — | 1/4 | RUNNING |
| paper #2 momentum k56 | own clock | +14.35% | +26.30% | 0.00% | — | 4/4 | 8/26 weeks |
| paper #2 momentum k91 | own clock | +13.91% | +17.43% | 0.00% | — | 4/4 | 8/26 weeks |
| daily book | own clock | +0.30% | +5.38% | 0.79% | — | 3/4 | 117 trades scored |
| checklist ≥ 5 | own clock | -0.53% | +3.68% | 0.53% | — | 3/4 | 65/30 scored |