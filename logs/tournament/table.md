# Paper tournament — tournament_v1 (2026-12-30 00:23 UTC)

Pre-registration: `logs/backtest_reports/prereg_tournament_20261026.md` · rules_hash `ce6337a4bd97ea7c` · paper only, no orders.

**Bar:** Stage 1 (2026-11-02 → 2027-01-31): an entrant whose drawdown passes 15% is out; at the end at most 2 entrants with net > 0 and a Sharpe above every random control go on. Stage 2 (2027-02-01 → 2027-08-01, fresh data): PASS = daily mean > 0 by a one-sided t-test, Holm at 5% across the picks; drawdown > 15% = FAIL. A PASS is not an order to trade real money.

Week = Mon–Sun ending 2026-12-27. Entrants and controls are at 10% volatility; per-trade lanes are % of the account at 0.5% risk per trade, by signal week, and fill in as 2-day windows close. Sharpe shows after 8 weeks. The leader is not a winner: selection 2027-02-01, confirmation to 2027-08-01.

| lane | role | week | since 11-02 | max DD | Sharpe | weeks green | status |
|---|---|---|---|---|---|---|---|
| 28-day momentum | entrant | -1.62% | +9.16% | 8.38% | 1.94 | 5/8 | stage 1 · week 9/13 |
| new-listing short, BTC-hedged | entrant | +0.19% | -2.17% | 4.06% | -2.27 | 2/8 | stage 1 · week 9/13 |
| BTC trend, long only | entrant | +0.00% | +0.00% | 0.00% | — | 0/8 | stage 1 · week 9/13 |
| funding carry 7d | entrant | -0.66% | -10.01% | 15.27% | -2.35 | 2/8 | KILLED 2026-12-15 |
| random control 1 | control | +1.53% | -4.65% | 8.04% | -1.62 | 5/8 | control |
| random control 2 | control | +0.41% | -7.21% | 7.80% | -6.95 | 1/8 | control |
| random control 3 | control | -0.14% | -7.22% | 8.06% | -3.61 | 2/8 | control |
| paper #3 blend | own clock | -1.08% | -2.12% | 4.35% | -1.69 | 3/8 | RUNNING |
| paper #2 momentum k56 | own clock | -3.52% | +29.04% | 6.53% | 4.42 | 6/8 | 12/26 weeks |
| paper #2 momentum k91 | own clock | -3.52% | +11.07% | 8.34% | 1.77 | 6/8 | 12/26 weeks |
| daily book | own clock | +1.54% | +10.55% | 1.10% | 5.63 | 6/8 | 161 trades scored |
| checklist ≥ 5 | own clock | -0.55% | +2.89% | 2.04% | 2.20 | 5/8 | 88/30 scored |