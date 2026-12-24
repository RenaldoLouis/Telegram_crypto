# Paper tournament — tournament_v1 (2026-12-24 09:15 UTC)

Pre-registration: `logs/backtest_reports/prereg_tournament_20261026.md` · rules_hash `ce6337a4bd97ea7c` · paper only, no orders.

**Bar:** Stage 1 (2026-11-02 → 2027-01-31): an entrant whose drawdown passes 15% is out; at the end at most 2 entrants with net > 0 and a Sharpe above every random control go on. Stage 2 (2027-02-01 → 2027-08-01, fresh data): PASS = daily mean > 0 by a one-sided t-test, Holm at 5% across the picks; drawdown > 15% = FAIL. A PASS is not an order to trade real money.

Week = Mon–Sun ending 2026-12-20. Entrants and controls are at 10% volatility; per-trade lanes are % of the account at 0.5% risk per trade, by signal week, and fill in as 2-day windows close. Sharpe shows after 8 weeks. The leader is not a winner: selection 2027-02-01, confirmation to 2027-08-01.

| lane | role | week | since 11-02 | max DD | Sharpe | weeks green | status |
|---|---|---|---|---|---|---|---|
| 28-day momentum | entrant | -0.04% | +10.78% | 8.38% | — | 5/7 | stage 1 · week 8/13 |
| new-listing short, BTC-hedged | entrant | -0.01% | -2.36% | 4.06% | — | 1/7 | stage 1 · week 8/13 |
| BTC trend, long only | entrant | +0.00% | +0.00% | 0.00% | — | 0/7 | stage 1 · week 8/13 |
| funding carry 7d | entrant | +0.37% | -9.35% | 15.27% | — | 2/7 | KILLED 2026-12-15 |
| random control 1 | control | -2.66% | -6.18% | 8.04% | — | 4/7 | control |
| random control 2 | control | -0.46% | -7.62% | 7.62% | — | 0/7 | control |
| random control 3 | control | -0.95% | -7.08% | 7.91% | — | 2/7 | control |
| paper #3 blend | own clock | +0.18% | -1.04% | 3.70% | — | 3/7 | RUNNING |
| paper #2 momentum k56 | own clock | -3.01% | +32.56% | 3.01% | — | 6/7 | 11/26 weeks |
| paper #2 momentum k91 | own clock | -4.82% | +14.60% | 4.82% | — | 6/7 | 11/26 weeks |
| daily book | own clock | -1.10% | +9.01% | 1.10% | — | 5/7 | 152 trades scored |
| checklist ≥ 5 | own clock | -1.49% | +3.44% | 1.49% | — | 5/7 | 86/30 scored |