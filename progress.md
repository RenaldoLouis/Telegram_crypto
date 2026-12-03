# Crypto Screener — Progress Tracker

_Last updated: 2026-09-23 (v13.0 — unified trade model)_

---

## What This Project Does

A personal, automated crypto analyst that scans every 2h on GitHub Actions (plus 3×/day locally) and delivers the **best mechanical trade setups** (quality over quantity — often 0-1 EXECUTE plus a WATCH candidate) on Bybit USDT perpetuals to your Telegram — with full trade plans (entry, stop, targets, R:R). It self-evaluates past recommendations against actual price data and feeds results into fully algorithmic rules and readouts. **Zero Claude API usage anywhere (policy since 2026-09-10).**

```
Momentum Pulse (every 2h, GitHub Actions, free)
    → Bybit API: fetch 50 tickers (single call)
    → Compare vs previous snapshot → detect volume/price acceleration
    → Flag coins: big move (>8% + >$200M), vol accel (>3x), funding squeeze
    → Market regime detection: risk_off / cautious / neutral / risk_on (from 50-ticker aggregate)
    → Save to logs/momentum/hot_list.json (48h expiry + regime)
    → Telegram alert: regime changes + new coin flags
    ↓
Bybit API (100 tickers, single call)
    ↓
Python pre-filter (knowledge-based scoring, free)
    → Load hot list (dynamic watchlist from pulse) + market regime
    → Disqualify: <$10M turnover or <$50M OI
    → Score by: price action, funding extremes, liquidity, OI+move combos
    → Volume acceleration bonus: hot list coins get +2 (>2x) or +4 (>5x)
    → Keep top 30 + watchlist (BTC, ETH, SOL) + hot list
    ↓
Fetch 4 timeframes per coin (15m, 1h, 4h, 1D)
    → RSI(14), EMA 20/50, MACD(12,26,9), volume spike ratio, breakout flags, ADX(14), range_pct per TF
    → SMA(200) on 1D only (long-term trend filter, requires 210 daily candles)
    → **Validated signal check on 1h + 4h** (4 cross-TF confirmed formulas, zero extra API calls)
    ↓
Claude (Sonnet 4.6 daily, extended thinking enabled) analyzes as professional trader
    → **BACKTESTED SIGNALS section**: prioritizes empirically-validated setups when they fire
    → BTC Daily Trend Guard: extracts BTC 1D trend/RSI/ADX, blocks correlated alt longs when bearish
    → ADX-based market type: ADX < 20 = ranging (use range setups), ADX > 25 = trending (trend_pullback OK)
    → Market regime awareness: risk_off/cautious → favor shorts, risk_on → favor longs
    → Drought alert: 15+/20 recent losses → SEVERE DROUGHT, max 1-2 setups
    → Losing streak circuit breaker: 5+ consecutive SLs → max 2 setups, strict quality gate
    → Dead cat bounce detection: daily RSI sub-35 bounce ≠ trend pullback
    → Professional trader mindset (don't chase, trap awareness, realistic targets)
    → Multi-TF confluence scoring (4/4=High, 3/4=Medium, 2/4=Low)
    → R:R target: 1.5:1 (floor AND ceiling — MFE data proves higher targets unreachable)
    → Volume hard gate: low volume environment → max 2 setups
    → Extended thinking: reasoning in separate thinking block (not in output)
    → Outputs 0-3 ranked setups (quality over quantity) + structured JSON with reasoning
    ↓
main.py parses JSON → validates against rules (Python, free) → saves to logs/setups/ (incl. regime + reasoning)
    ↓
Brief archived to logs/briefs/ (clean: JSON stripped + pre-analysis stripped)
    ↓
Telegram delivery (HTML formatted, retry on failure, plain text fallback)
    ↓
Weekly eval (weekly_eval.py, run Sundays or whenever)
    → Evaluates NEW setups from last 7 weeks only (not all-time)
    → Loads ALL past evaluations for cumulative learning
    → Fetches actual prices from Bybit for each past setup
    → Scores: triggered? stop or target hit first? actual R:R? MFE?
    → Breakeven stop model: after T1 hit, stop moves to entry (0R worst case, not -1R)
    → Partial profit model: blended_rr = 50% at T1 + 50% trails with BE stop
    → Tiered Knowledge Distillation:
      Layer 1: lifetime_stats.json — incremental counters incl. by_regime, by_rule_applied (O(1) update)
      Layer 2: strategic_rules.md — algorithmic rules + delta insights (~600-800 tokens, sent to Claude)
      Layer 3: recent_performance.md — rolling 4-week trade details (~800 tokens, sent to Claude)
      Human:  summary.md — full report with all tables (NOT sent to Claude)
    → Claude reads strategic_rules + recent_performance + validation checklist → feedback loop
    → Total performance tokens: ~1,500-1,800 (FIXED regardless of history length)
    ↓
Delta analysis (auto-triggered every 15 new evaluated trades)
    → Grades previous insights: EFFECTIVE → confirmed, INEFFECTIVE → expired
    → Finds 2-5 new patterns, outputs ACTION rules
    → Updates rule_registry.json + appends to strategic_rules.md
    → Cost: ~13.5k tokens per analysis (~every 2 weeks)
    ↓
Quarterly deep analysis (quarterly_analysis.py, manual — still available for deep-dives)
    → Feeds lifetime_stats.json + recent trades to Claude
    → Finds non-obvious patterns: temporal, symbol-specific, interaction effects
```

---

## Current Status & Roadmap (READ FIRST when resuming)

> **2026-09-23 — READ THIS FIRST (v13.0).** A whole-system audit found the backtester, the live builder and the evaluator each simulated a DIFFERENT trade, so six months of "no edge" numbers are non-comparable (neither proof nor disproof). v13.0 rebuilt the chain: `signal_rules.py` (closed-bar detection, shared), `trade_sim.py` (one simulator: market@next-15m-open, wick stops, T1 partial + BE + +0.3R trail, costs, `profitable`), `unified_backtest.py` (the ONLY validation path), evaluator on the same simulator (`eval_engine="v2_market_open"`), WATCH gated (`WATCH_REQUIRES_GATES`), signal freshness gate (`SIGNAL_MAX_AGE_MIN`), version marker v13.0. **Success metric is now the user's: ≥70% of surfaced suggestions profitable net of cost (partial model) over ≥30 forward trades, with net expectancy > 0.** First unified backtest: NOTHING ships; everything runs as WATCH; one candidate (`range_reversion_short` + volume gate). Full changelog entry below; everything under this banner that predates 2026-09-23 describes the pre-v13 state.
>
> **2026-10-05 — STATE.** Two pre-registered forward tests run in parallel, nothing is traded: **#1** `range_reversion_short` 4h + volume gate (per-trade, WATCH, n=0 after a gate-parity bug was fixed 2026-10-04 — `WATCH_GATE_PARITY="harness"`; hard expiry 2026-12-31) and **#2** the weekly cross-sectional momentum L/S book (`xs_momentum_paper.py`, crypto-only, k=56/91, first scored week 2026-10-12, decision at n=26 weeks). Closed as dead ends 2026-10-04/05: regime label (not informative), funding carry alone (NO), Massive.com data (spot-only, skip). Infra: WG_CONF rotated to a Japan ProtonVPN server; 5 CI shots per 4h close. Next checkpoints: fork-A liq-cluster re-run ~10-08; first paper score 10-12; weekly `eval-scan`.
>
> **2026-10-16 — STATE.** Forward test #1 at n = 3/30 (2 green, 1 red; 66.7% / +0.105R; pace ≈1.9/week → projected n ≈ 24 at the 2026-12-31 expiry, so it will likely EXPIRE unless the pace picks up). Paper test #2 at 1/26 weeks per book. **New this day:** (1) the brief now carries an **Engine View** — the best recent shadow candidates with their measured numbers under a "below bar, not a recommendation" label — because 149/154 briefs were empty; a forced daily pick was measured first and is breakeven (TEST 54.5% / −0.11R; live 68.8% / +0.001R), so the bar did not move. (2) A **monthly review** now runs itself: `weekly_eval.py` writes `logs/performance/monthly/facts_<date>.md` every 30 days (pure Python; pre-registered tests judged by their own rules, hit-rate band, shadow lane, daily-pick study, fade check, coverage, recommendation ledger), and `eval-scan` on the Mac adds a **report-only Codex review** (read-only sandbox, figure-checked, recommendations recorded + graded, never applied). First facts file already says the frozen rule is **fading in the backtest** (Sep 50% / −0.33R vs prior months 84% / +0.43R). (3) `backtest` alias → `unified_backtest.py`. Next: read `review_2026-10-16.md`; next facts ≈ 2026-11-15.
>
> **2026-10-19 — SCALP / HOLD-TIME STUDY: pre-registered, run, CLOSED (both parts).** User idea: 1:1 (max 1:1.5) targets on 15m, shorter holds, less news exposure. Bar written first (`logs/backtest_reports/prereg_scalp_study_20261019.md`), run with `scalp_study.py` on the one trade model, 30 symbols, 2026-04-22 → 10-19. **A — 15m scalp: FAIL.** The 7 price rules on closed 15m bars, whole position at the target, 4h max hold: TEST 1:1 **46.6% / −0.164R** (n = 9,005), 1:1.5 39.8% / −0.173R — *below* the no-skill baseline (alternating long/short every 18th bar: 48.5% / −0.129R). Gross R ≈ 0: on 15m these rules predict nothing, fees are the whole result. No month positive, no rule a lead (best: `range_reversion_long` 1:1.5 TEST 44.8% / −0.012R). **B — today's signals with a 12h hold cap: NO EFFECT** (TEST net −0.003R, hit rate −2.2pp: the cap turns later T1/T2 wins into expiries). **+ news blackout (CPI / NFP / FOMC): NO EFFECT** — the 115 trades near scheduled news were *better* than the rest (55.7% / −0.007R), so skipping them made TEST worse (−0.020R). Nothing changes live; FT#1 untouched. Side reading from the fresh-window B0 run: `failed_breakout_short` 4h TEST 58.8% / +0.003R (n = 136) — below the 60% surface bar, consistent with its replication item. Report: `logs/backtest_reports/scalp_study_20261019.md`.
>
> **2026-10-21 — TRADER'S CHECKLIST: first selector to hold on four periods; forward log running.** The user's method (4h/1h trend, supply/demand zones, trendlines, MA200 + the Orion-style numbers: BTC trend, funding, open interest, volume) is now one module, `checklist.py`, scored on every live candidate (logged only — no pick changed). Pre-registered tests: as a stand-alone 15m-trigger method → NO; as a selector of our candidates at the pre-set threshold (≥ 4) → BETTER-BUT-NEGATIVE; the post-hoc "score ≥ 5" then PASSED its own pre-registered confirmation on Nov 2025 – Mar 2026 (61.9% / +0.137R vs −0.050R, n 286). Over all four periods ≈ 62% / +0.095R, n 629, but the side that carries it flips between periods. Next: the forward log reaches 30 scored score ≥ 5 candidates (~2–3 weeks; shown in the Monday review) → the user decides whether the daily book picks by score. Also closed today: fork A with the liquidation side corrected → FAIL. Details: changelog 2026-10-21 (1)–(3).
>
> **2026-10-19 (evening) — REALIGNMENT: DAILY TRADER BOOK + WEEKLY REVIEW (user decision). READ THIS FIRST.** The user rejected months-long decision dates ("a trader for a living trades every day and reviews every week"). Live now: up to **3 picks a day** from the gated candidates, both directions, first come first served across the 4h scans (fixed priority within a scan), shown as trades under a **BTC-first market section** (trend, volume vs average, funding, open interest, levels, breadth, **liquidations** — the collector runs again inside the scan keeper); a morning brief every day after the 00:00 UTC close; a **Monday weekly review** (`weekly_review.py`, file + Telegram) with the rule *direction or setup with ≥ 20 scored picks and net < 0 → cut*. **Paper trial 2026-10-19 → 11-01; the user decides on real size after the 2026-11-02 review.** Honest baseline measured first: the same policy on live data 09-23 → 10-17 = 61.2% / −0.018R (shorts +0.154R, longs −0.290R). Forward test #1, paper test #2 and every lane readout are unchanged. **Also found:** our liquidation studies read Bybit's side backwards ("Buy" = a LONG was liquidated) — see the backlog. Details: CLAUDE.md UPDATE 2026-10-19, changelog 2026-10-19 (3).
>
> **2026-10-19 (later) — SINGLE-COIN TREND-FOLLOWING STUDY: pre-registered, run → CANDIDATE (weak), NOT taken forward.** User asked "we're missing something — there are opportunities every day"; the one untested shape was breakout entry + trailing stop + let winners run, judged on **profit, not win rate** (user decision). Bar written first (`logs/backtest_reports/prereg_trend_study_20261019.md`), run with `trend_study.py`: 15 majors, 2023-10-21 → 2026-10-19, daily breakout, 3 × ATR(20) chandelier stop on 4h bars, 60-day max hold, taker fees + actual funding. **N = 20: TEST +0.064R/trade (n = 210, PF 1.19, 95% CI −0.07..+0.20), TRAIN +0.063R; whole period +34R ≈ +5.7%/y at 0.5% risk per trade, max DD 26.6R (13%), losing streaks up to 16.** N = 55: ≈ 0 over 3 years. Both CANDIDATE under the bar (PF < 1.3, DD > 20R). **Decisive context: random entries with the same exit did as well** (ALL +0.058R vs +0.063R; TEST +0.131R vs +0.064R) — the breakout adds nothing; the profit is market direction (longs won in 2023–24, shorts won in the 2025–26 TEST period), not a repeatable entry edge. Pre-reg allows an optional paper test for a CANDIDATE; **not taken** — it would only measure the market's direction. The market-neutral form of the same idea (cross-sectional momentum, paper test #2) is already running and is the better bet. Report: `logs/backtest_reports/trend_study_20261019.md`.
>
> **2026-10-19 (night) — DAILY BOOK REPLAYED ON 6 MONTHS OF HISTORY → LOSES; "80% at 1:1" MEASURED.** User: "why wait for the paper trial — simulate our logic on past data." `daily_book_replay.py` runs the exact live `main.select_daily_picks` policy (3/day, fixed priority, one per coin, 48h dedup) over the 2026-09-23 unified backtest (29 symbols, 03-29 → 09-23): **526 picks, 54.9% / −0.087R, −45.5R; 5 of 6 full months red (only Aug +0.05R); longs −0.124R, shorts −0.040R; shorts-only policy −0.058R; 1/day −0.180R; TEST third 59.2% / −0.016R** (≈ the live replay 61.2% / −0.018R). Only `range_reversion_short` is green (n = 15 in 6 months — too rare for a daily book). ⇒ the Nov 2 decision is already answered by history: the book as built has no edge; the paper trial still checks the plumbing. Then the user asked for ~80% at 1:1 — `win_rate_geometry.py` (whole-position bracket, 1R stop, kR target, 2-day max, same costs) on the same 1,884 signal entries vs 9,420 random-entry twins (same symbol + stop size, random 4h close, random side): **at 1:1 our signals hit 48.7% vs random 49.2% (theory 50%); at a 0.25R target random entries hit 78.3% — our signals 77.4%; net is negative at every target for both.** Our signal entries are indistinguishable from random at every geometry; win rate is set by the target/stop ratio (no-edge hit rate = 1/(1+k)), and 80% at 1:1 would mean +0.6R gross per trade. Research on what's missing: `research/edge_sources_20261019.md`.
>
> **2026-10-20 — DAILY LONG/SHORT BOOK: pre-registered, run → NO (both signals); CARRY LINE added to the Monday review.** User: "do both." (1) `xs_daily_backtest.py` under `logs/backtest_reports/prereg_xs_daily_20261020.md` (written before the code): daily-rebalanced decile L/S on 501 crypto-only perps, 509 days (2025-04-12 → 2026-10-03), same sizing/costs as paper #2. **`basis_24h` (long lowest trailing-24h funding, short highest): Sharpe 0.07 (H1 0.49 / H2 −0.29), MDD 37.6%, 44% weeks green → NO** — the book received ~183%/yr in funding and lost about the same on price (deep-negative-funding coins keep falling). **`btc_catchup` (long coins that lagged BTC's last daily move): Sharpe −0.87 → NO** — gross ≈ 0, costs 38%/yr. Random baseline mean −1.33, p95 0.17. Correction recorded: the lead-lag paper (Guo et al. 2024) is a *minute*-frequency effect (≈10 min), not daily as the 2026-10-19 note said. (2) **`carry_monitor.py` → a "Carry" section in `weekly_review.py`** (file + Telegram, Mondays): BTC/ETH perp funding paid to shorts (7d / 30d, annualised), each coin's next quarterly USDT future basis held to expiry, round-trip fee vs weeks of funding, the three tail risks. Description only. First live read (2026-10-20): BTC funding 5.1% (7d) / 3.7% (30d); BTCUSDT-25DEC26 basis 5.7%, 66 days, $143k 24h turnover (thin). Tests: `test_daily_book.py` 6/6. Report: `logs/backtest_reports/xs_daily_20261020.md`; research §9.
>
> **2026-10-20 (later) — TOP-DOWN ENTRY (4h + 1h direction, 15m trigger): pre-registered, run → V2 BETTER-BUT-NEGATIVE, V3 NO; nothing changes live.** User idea: "take the 4h and 1h, then put the trade in on the 15m." `mtf_entry_study.py` under `logs/backtest_reports/prereg_mtf_entry_20261020.md`, on the 1,884 live-rule signals (V1 re-simulated exactly, max |Δ| 0.0000R). TRAIN / TEST (60/40, TEST from 07-20): **V1 today's entry** 57.0% / −0.052R · 53.2% / −0.120R; **V2 4h + 1h agree** 59.5% / −0.007R · 53.2% / −0.111R (the in-sample "−0.046R" lift was almost all TRAIN); **V3 agree + 15m trigger** (close beyond the prior 4 bars, stop at the 8-bar 15m swing, 4h wait) 52.2% / −0.196R · 62.8% / −0.011R — the halves disagree → noise. Random-entry control at next open 56.2% / −0.046R · 55.2% / −0.048R — again no worse than our signals. Report: `logs/backtest_reports/mtf_entry_20261020.md`.
>
> **2026-10-20 (later still) — INDICATOR STUDY (MA200, Bollinger, Accumulation/Distribution): pre-registered, run → nothing profitable; nothing changes live.** User: "can we use MA200, Bollinger, distribution/accumulation?" `indicator_study.py` under `logs/backtest_reports/prereg_indicators_20261020.md`. **A — filters on the 1,884 live-rule signals** (best bucket picked on TRAIN, read on TEST from 07-20; baseline TRAIN 56.8% / −0.054R, TEST 53.6% / −0.116R): MA200 daily "with the trend" TRAIN 62.1% / **+0.092R** → TEST 54.7% / −0.103R; Bollinger "outside the band" TRAIN 65.7% / **+0.089R** → TEST 57.6% / −0.093R; Bollinger squeeze TRAIN +0.008R → TEST −0.063R (all three HELPS-BUT-NEGATIVE); MA200 4h, Chaikin A/D and OBV slope → NO (A/D and OBV even flip sign between halves). **B — stand-alone 4h rules:** Bollinger band fade 51.5% / −0.123R (worse than random entries), squeeze breakout 56.1% / −0.022R (random reference on TEST +0.014R) → both NO. Lesson repeated: TRAIN lifts of +0.09R vanish on TEST. Report: `logs/backtest_reports/indicators_20261020.md`.
>
> **PRE-REGISTERED — CVD ON-VENUE TEST (fork #4 Phase 2; written 2026-10-16 BEFORE the run; user-approved "go with the recommendation").** *Why now:* the CVD collector has run since 2026-08-17 (197 CI artifacts, 738k minute buckets, 19 symbols, 60.0 days, 67% hour coverage) but the loader was never built and the first artifacts expire 2026-11-15 — all artifacts were downloaded and merged into `logs/cvd/ci/` today. The lead to confirm is the 2026-08-17 Binance finding: a `cvd_slope`-CONFIRM filter (flow momentum aligned with the trade) lifted `rsi_rejection_short` by +0.11..+0.13R net, monotonic in the threshold and OOS-stable — on PROXY data. Honest prior: `rsi_rejection_short` is DISABLED under v13 (39% test), so the filter must now earn its place on the v13 rules. *Subject:* `cvd_slope` exactly as `cvd_backtest.add_deep_flow` (k = 6 bars, denominator = 20-bar mean |delta| × k), computed from Bybit minute taker buckets on bars with ≥ 80% minute coverage (others NA — excluded from baseline AND buckets), slope over the last 6 VALID bars within 12 calendar bars; attached to every trade of `unified_backtest.py --cvd` (same trade_sim, `ENTRY_MODEL=limit_open`, costs), 19 CVD symbols, klines 75 d, all v13 rules on their TFs **plus `rsi_rejection_short` 4h/1h re-enabled for this study only**; chronological 60/40 split by signal time among CVD-available trades, per rule/tf; thresholds thr ∈ {0.05, 0.10, 0.20, 0.40}; confirm = aligned & |slope| ≥ thr, contra = opposed. *Decision (`unified_backtest.cvd_study`, printed in the report):* **PASS** → build a slope-confirmed shadow-lane variant with its own forward clock, if ≥ 1 rule/tf has a thr where TEST confirm n ≥ 30, TEST confirm profitable% ≥ TEST baseline + 5 pp, TEST confirm net > TEST baseline net and > 0, TRAIN confirm beats TRAIN baseline (profitable% and net), and TRAIN is monotonic (confirm net at thr 0.40 ≥ at 0.05). **INCONCLUSIVE** → ONE extension only: keep collecting, re-run ~2026-12-15 on ~120 d under this same bar, that re-run is final — if some rule/tf has confirm > baseline (profitable% and net) on BOTH halves with TEST confirm n in [15, 30). **FAIL** → fork #4 closed, collector cron removed (like fork A), Phase 5 (ML meta-filter) loses its last planned input and is closed too — if nothing reaches the INCONCLUSIVE condition. *Multiple testing:* up to 7 rules × 2 TFs × 4 thresholds ≈ 56 confirm cells → expect 1–3 chance "winners" at 5%; the TRAIN/TEST agreement, the monotonicity requirement and the n floor are the guards; one cell passing without them is not a pass.
> **Amendment, same day (2026-10-16, before any bucket outcome was read — a measurement repair, not a rule change; same class as the 2026-10-04 WATCH-parity fix).** The first run under the bar above produced **zero** 4h trades with a valid `cvd_slope` (and 3–7% of 1h trades), so the harness could not judge anything (verdict label corrected to NOT_RUN; a missing measurement is never a FAIL). Cause, measured from the store: inside covered hours the collector captured a **median 45 of 60 minutes** (p10 = 11; 660 dropouts of 6–60 min — pybit's WS, below the 10-min stall watchdog), so only 12% of 4h bars / 30% of 1h bars reached the 80% minute-coverage gate and no run of 6 valid bars within 12 ever formed. Repair: **minute coverage floor 80% → 50%, and each valid bar's delta is scaled by 1/coverage** (the captured minutes are a sample of the bar — the normaliser is built from the same scaled bars, so the slope's scale is unchanged). Everything else (k, denominator, 6-valid-within-12, thresholds, split, PASS/INCONCLUSIVE/FAIL conditions, n floors) is untouched. Known residual: 33% of hours have no data at all (CI/VPN gaps) — bars there stay NA. If the verdict is INCONCLUSIVE, the extension must also fix the collector's within-hour dropouts (reconnect on silence > 2 min, not 10), or the re-run will be as thin.
> **RESULT (2026-10-16, same day, under the amended definition): FAIL → fork #4 CLOSED.** 724 trades (19 symbols, 75 d), **183 with a valid `cvd_slope`**; 24 confirm cells. No rule/tf reached the INCONCLUSIVE floor (TEST confirm n ≥ 15 with confirm > baseline on both halves): the largest TEST confirm bucket anywhere is n = 11. On the rule the Binance lead came from, `rsi_rejection_short` 1h (n = 58 with CVD), confirm was WORSE than baseline on TRAIN (52.9% / −0.135R vs 55.9% / +0.001R) and marginal on TEST (54.5% / +0.156 vs 54.2% / +0.120); its 4h variant had TRAIN n = 7 at 14%. `failed_breakout_short` 4h points the right way on both halves (TRAIN confirm 71.4% / +0.60 vs 63.6% / +0.36; TEST 71.4% / +0.53 vs 62.5% / +0.32) but on TEST n = 7 — noise, recorded as an observation only. Honest reading: **no on-venue evidence for the effect, and this collector's data (33% of hours empty, median 45/60 minutes inside covered hours) cannot see a moderate one** — the pre-registration maps that to closing the fork rather than paying for another thin cycle. Actions: CVD collector cron removed (manual dispatch kept, store `logs/cvd/ci/` kept), dropped from `collector_health.yml`, Phase 5's last planned input gone → Phase 5 closed. Report: `logs/backtest_reports/unified_20261016_cvd.md` § (g).
>
> **2026-10-08 — STATE.** **Fork A (liquidation clusters) FAILED its pre-registered re-run → fork C, closed, no further extension** (near-ring TEST −0.114 vs ALL −0.101; the first-pass lead decayed to ~0 on the new data; changelog 2026-10-08). The per-trade screener now rests on forward test #1 alone (n = 2/30, both green, both fired after the 10-04 gate-parity fix); product #2 is the live money-engine candidate (first score 10-12). The eval readout was also corrected: the VERDICT line no longer counts the shadow lane or n < 30, and cross-run duplicates (CI and Mac scanning the same close) are now marked `status="duplicate"`. CI alone caught only 6/18 4h closes from 10-05 to 10-08 (GitHub delays scheduled runs by hours); the Mac launchd scan covers the rest.
>
> **2026-10-12 — STATE.** Nothing is decidable: forward test #1 n = 2/30 (one new fire gap-skipped, one pending), paper test #2 week 1 scored (k56 +3.17%, k91 +0.72%; 1/26; the Monday crons were dropped and the CI rebalance overran its timeout, fixed). **The Mac is out of the critical path:** `scan_keeper.yml` scans every 4h close from a long-running CI job that does not depend on the GitHub scheduler, and it auto-runs the evaluator daily and the paper test on Mondays. Check coverage with `logs/scan_keeper/coverage.jsonl`, and the daily health alert covers missed closes. Next look: Monday 10-19.
>
> **2026-10-25 — STATE (daily book week 1).** The book lost: 13 of 21 picks scored, 23% profitable, −0.57R/trade, −7.5R; longs −1.16R (3, one bet), shorts −0.40R (10). The whole gated pool agrees with the pre-launch baseline: shorts ≈ breakeven (−0.02R, n 41), longs −0.62R (n 31). No cut flag yet; the user keeps the cut rule as written until the 2026-11-02 review. Checklist score ≥ 5: 6/30, −0.71R. FT#1 n = 4 (projected ≈ 18 at expiry). Paper #2 2/26, both green. Fixed: the scan is now crypto-only (stock/ETF perps had reached the book), and gap-skipped picks are labelled in the weekly review. Changelog 2026-10-25.

> **2026-10-25 (later) — FORWARD PAPER TEST #3 LIVE: the 4-sleeve blend at 10% volatility.** Same day: 11 classic strategies → all NO (playbook study); then an edge search on every Bybit perp incl. delisted with a locked 2025–26 holdout (114 variants, 0 finalists; the user-waived best blend made +35% at 20% vol out of sample, 14/22 months green, but missed the drawdown limit by 0.6 pt — holdout spent). User: "yes build the paper test." `blend_paper.py` + `blend_paper.yml` (daily after 00:00 UTC, scan-keeper dispatch + 3 crons) record the frozen `volman_combo_4_sleeves` book at 10% vol every day and score it; Telegram line on Mondays, month verdict at month end. **First decision: close of 2026-10-25; first weekly line Mon 2026-11-02; first month verdict 2026-12-01 (November); interim read end of January; decision after 6 full months (Nov – Apr) — PASS needs net > 0, ≥ 4/6 months green, Sharpe ≥ 0.75, DD ≤ 12.5%; KILL any time at DD > 15% or 4 red months in a row** (`prereg_blend_paper_20261025.md`). The book holds ~50–160 positions — a PASS leads to an execution decision (hand-tradeable reduced version with its own test, or Phase B automation), not straight to money. Changelog 2026-10-25 (4).

> **2026-10-26 — STATE + FORWARD PAPER TOURNAMENT LIVE (shakedown; stage 1 counts from 2026-11-02).** Check-in: all automation ran (46/46 4h closes scanned since 10-19, a morning brief every day — one duplicate from the backup pulse scan on 10-23 — liquidation feed 24/24 h, checklist stamped on 64/65 candidates). Daily book week 1: 21 picks, 15 scored, 27% / −0.49R, −7.4R; longs 0/4 (−1.14R; −3.5R of it was one same-bar BTC/OP/SOL `liquidity_sweep_long`), shorts 36% / −0.26R; no cut yet. Checklist ≥ 5: 7/30, 29% / −0.40R. Paper #2 3/26 (k56 +1.18%, k91 +6.85%); paper #3 day 1 (−0.06%, the opening cost). **User idea "a Go bot + Discord to search for the best strategy" → no** (speed was never the limit; more variants = better-looking noise; holdout spent). The honest version, approved: **`tournament_paper.py`** runs the blend's four sleeves alone at 10% vol + 3 random-control books forward, in the paper-#3 job. **Stage 1 2026-11-02 → 2027-01-31: kill at DD > 15%; ≤ 2 picks with net > 0 and Sharpe above every control. Stage 2 2027-02-01 → 2027-08-01 on fresh days: Holm t-test at 5%** (`prereg_tournament_20261026.md`). Measured first: a no-edge book passes paper #3's 6-month bar 23% of the time (1 of 10 such books: 93%) — so no crowning the 6-month leader; stage 2 is underpowered (true Sharpe 1.5 passes 28% alone) and says so. Weekly table: its own Monday Telegram message after paper #3 (the Monday review runs earlier). The daily book keeps running as a paper lane after the 11-02 review (user decision). Changelog 2026-10-26.

> **2026-11-02 → 11-05 — STATE: no edge proven; the daily book stays paper; the backtest engine now scores the trade the evaluator scores; the weekly NEW-INPUT cadence ran two weeks → every input NO.** **11-02:** daily-book paper trial 10-19 → 11-01 = 36 scored, 42% / −0.23R / −8.3R → no real size (user keeps it as a paper lane; the cut rule flags shorts only because they reached n = 20 first — longs are worse, −0.59R — not applied). `failed_breakout_short`'s forward record (+0.28R/bet, 62 bets, beat random) checked under two pre-registrations: it did not survive 12 months of history with the live coin selection rebuilt (−0.015R, n 1,253; beats random shorts but not costs) → lead CLOSED, R-2026-10-16-1 refuted. `unified_backtest` aligned with `weekly_eval` (scan lag, live structural T1/T2, gap-skip; `engine_parity.py`: engine − live +0.077 → +0.025R; the rest is late scans ≈ −0.07R each) — pre-11-02 backtests were 0.02–0.08R optimistic, `range_reversion_short` falls to ≈ 0 (forward test #1 judged on forward data only; `EXPECTANCY`/`TEST_N` NOT re-derived → user decision open). Pre-filter OI bug fixed (coins vs dollars; the scanned universe changes from 11-02 — a dated clarification for every forward lane). **11-03 → 11-05, new-input cadence (user: one NEW data input per week, pre-registered, graded train/test inside the week; pass → shadow lane, fail → closed):** week 1 — Binance order-book depth (filter NO, signal NO), the post-hoc "fade the book" cell confirmed on the untouched 2024-25 year → NO (the lift was direction mix, 93% shorts), Binance crowd/top-trader positioning (NO, NO); week 2 — cross-venue funding & basis dispersion Bybit vs Binance vs OKX (filter NO by PF only — the basis-tilt fade was the first fit-selected variant to hold out of sample, +0.19R; signal NO), confirmed on the same untouched year → NO (gap +0.05R, long-side only, book still −0.05R). Ledger with every input, verdict, data store and the untried candidates: **`research/new_inputs_ledger.md`**. The 2024-25 year has now been read twice; the next confirmation needs an older window. Other lanes unchanged: paper #2 at 4/26 (k56 −7.6%, k91 −2.9%), paper #3 + tournament counting from 11-02, forward test #1 likely expires 12-31. Next: the user picks week 3's input (Deribit options-implied data or stablecoin flows suggested).

> **PRE-REGISTERED FORWARD TEST (written 2026-09-23, BEFORE any v2-scored result exists — the bar below must not be edited after the fact).**
> **Subject:** `range_reversion_short` 4h with the `vol_spike ≥ 1.5` gate (the only unified-backtest candidate), surfaced as WATCH under `ENTRY_MODEL="limit_open"`, scored by eval engine v2 (`head_to_head.md` § "Eval engine v2 era"). The clock starts at the first v2-scored trade of this rule.
> **Frozen for the duration:** the rule's detection (`signal_rules.py`), its gate (`RANGE_REVERSION_SHORT_MIN_VOL_SPIKE`), the entry model and the management rules (`trade_sim.py`). Any change to these resets the clock. **Allowed in parallel:** widening the symbol universe (same rule, more independent draws — only after it passes chrono train/test on the wider set), shadow-lane paper variants (ungated version, liq-cluster- or CVD-confirmed variants), risk-engine code wired to nothing.
> **Decision at n = 30 v2-scored surfaced trades of this rule:**
> - profitable ≥ 70% AND net expectancy > 0 → promote to EXECUTE (`signal_rules.SIGNAL_TIER` → "execute"); the user trades it at SMALL size; the readout at n = 60 decides real size.
> - 60–70% profitable, or ≥ 70% with net ≤ 0 → extend to n = 50 under the same bar, no changes.
> - < 60% → the rule is retired and the 4h mean-reversion family is closed. Next product would be the weekly cross-sectional momentum system, with its own success metric agreed first.
> **Expected pace:** ~2.5 signals/week in the 30-symbol backtest universe (58 in 165 days); live ~1.5–2.5/week after the liquidity filter and dedup → n = 30 in ~3–5 months. n = 30 gives a Wilson 95% interval of roughly ±16 pp around 75%, which is why promotion at 30 means small size only.
> **Surfacing rules in force (2026-09-23):** every gated WATCH candidate whose rule has TEST hit rate ≥ `SURFACE_MIN_HIT_RATE` (0.60) on ≥ `SURFACE_MIN_TEST_N` (30) test trades is surfaced — no longer only the first — so the forward sample accrues at the rule's natural rate; `range_reversion_long` (73% on n = 11) therefore stays in the shadow lane.
> **2026-10-04 amendment (clock still at n = 0, so nothing is reset; user-approved):** (1) *Measurement repair, not a rule change* — the WATCH lane had been applying the EXECUTE-only gates (confluence ≥ 3/4, 4/4 refusal, long gates, caps) which `unified_backtest.py` never applied; the rule's 2026-10-02 SANDUSDT fire was dropped for confluence 1 < 3 while ~75 % of its validated trades had confluence 0–1. `WATCH_GATE_PARITY="harness"` makes the live WATCH population the validated one. The frozen items (detection, volume gate, entry model, management) are untouched. (2) *Hard expiry, pre-registered now:* if the rule has not reached n = 30 by **2026-12-31**, or reads **< 60 % profitable at any point after n = 20**, the 4h mean-reversion family is closed — no extension, no re-tuning. (3) Honest note: in the gated harness report the confluence-2/3 bucket looked better on TEST than 0–1 (76.9 % vs 60.7 %), but on n = 13 with a 3-TF measure that differs from the live 4-TF gate; a confluence-gated variant would be a NEW rule needing its own test, not this one. (4) Throughput: 11 days produced 4 fires in the top-45 universe — 1 dropped by the gate above, 2 outside the live universe (OI < $50M), 1 on a 4h close no CI run caught (37 % close coverage) → two more retry crons added; the WG endpoint rotation is on the user.
> **2026-10-08 clarification (n = 2, user-approved; thresholds unchanged, nothing reset):** "net expectancy" in the decision rule means the **managed trade**: the mean of `net_blended_rr` (50% at T1, BE/+0.3R trail, rest to T2/expiry, net of cost). That is the trade `profitable` already measures and the definition `trade_sim.summarize` used when `unified_backtest.py` validated this rule. The eval readout had been printing the full-position leg (`net_rr`) instead, a backtest/live mismatch (operating discipline #7). The clarified measure is the STRICTER one on every forward lane at the time of the change: this rule +0.737 → +0.665R, v2 shadow +0.025 → −0.004R, mechanical −0.036 → −0.048R. It was fixed before any decision could depend on it.
>
> **PRE-REGISTERED FORWARD PAPER TEST #2 — cross-sectional momentum ex-carry (written 2026-10-05, BEFORE the first scored week; first scoring 2026-10-12).** A SEPARATE product from the per-trade screener: a weekly, dollar-neutral long/short decile book, paper only, zero Claude, no order API. **Rules (frozen; `rules_hash 3d7e0eb5d26a0b61`, version `xs_mom_ex_carry_v2.1` in every weights file):** Bybit linear USDT perps, **crypto-only** (`symbolType` stock/ETF/commodity/forex excluded + pegged tokens XAUT/PAXG/USDC/USDE/USD1), listed ≥ 30 d, trailing-7d mean turnover ≥ $10M, the 10 most-negative-trailing-7d-funding names excluded (the carry basket, which fails on its own), ranked by trailing k-day return for **k = 56 and k = 91 (two books)**, long top decile / short bottom decile, equal weight, 10 % of leg per name (residual stays in cash), rebalanced every Monday 00:00 UTC on the closed daily bar, held one week; scored with taker fee 0.055 % + 0.03 % slippage per side on turnover and ACTUAL funding. Backtest basis (62 weeks 2025-07-20 → 2026-09-20, crypto-only): k56 net Sharpe 2.87 / MDD 15.5 % / 65 % weeks+, k91 2.60 / 21.7 % / 65 %; both halves > 2; survivorship-biased (delisted coins absent), 78 + variants tried → "eligible for a paper test", not proof. **Decision at n = 26 scored weeks per book:** net Sharpe ≥ 1.0 AND max drawdown ≤ 20 % AND ≥ 55 % weeks positive → PASS (eligible for SMALL real capital — user decision, and still needs the risk engine); net Sharpe < 0.5 → FAIL (retire); in between → extend to n = 52 under the same bar. **Kill rule at any n: max drawdown > 25 % → KILLED.** Any change to the rules restarts the clock. Runs on `.github/workflows/xs_momentum_paper.yml` (Mondays 00:20 / 00:50 UTC); state in `logs/xs_momentum/` (`weights_<monday>.json`, `scores.jsonl`, `scorecard.md`); one Telegram line per scored week.


_Narrative below written 2026-09-10; the banners above (2026-09-23 v13.0, 2026-10-05 STATE, the two PRE-REGISTERED FORWARD TESTS) are the current truth where they differ. Single source of truth for where the project stands and what to do next (the original plan file has been retired — this section supersedes it). Zero-Claude policy in effect: the project makes NO Claude API calls._

> **2026-10-16 alignment note — read before the narrative below.** Superseded in what follows: the metric ("+0.05R net" → the hit-rate bar), the scan schedule ("12 CI + 3 local" → the scan keeper at every 4h close + a 6×/day Mac backup), levers #2/#3 and Phase 5 (closed — see the Backlog), the monthly `backtest` re-validation with its "2nd consecutive pass" rule (the 2026-09-23 audit found those monthly flips were noise; `backtest` now runs the unified harness; promotion is forward-only via the pre-registered tests), and every mention of a live Claude lane (frozen history). Still valid: the 2026-08-09 meta-conclusion (price patterns ≈ fees — re-confirmed 2026-10-16: a forced daily pick is breakeven), the gotchas, the fork A / CVD history.

**Big picture.** The migration from *Claude-as-decision-maker* to a pure-Python **mechanical engine** is DONE — mechanical is the only setup source and Claude no longer touches the scan/decision path. Remaining goal is unchanged and unmet: **a proven edge — measured since 2026-09-23 as ≥70% of surfaced suggestions profitable net of cost over ≥30 forward trades WITH net expectancy > 0** (the "+0.05R net" bar was the pre-v13 metric; net expectancy stays as the guard, never the target — the 2026-08-02 audit showed the gross edge was mostly fees).

**CURRENT MODE = MECHANICAL-PRIMARY (flipped 2026-08-26, commit `8488cf7`).** `config.PRIMARY_SOURCE = "mechanical"`. Every `scan` (12 CI + 3 local) builds + delivers the **mechanical** brief. `main.py` gates the Claude shadow call behind `PRIMARY_SOURCE=="claude"`, so `analyzer.analyze()` is **never called on the scan path** anywhere → **zero scan Claude tokens**. **Claude spend is ZERO everywhere as of 2026-09-10** — delta analysis (the last call) is retired under the zero-Claude policy (`config.DELTA_ANALYSIS_ENABLED=False`); the learning loop is fully algorithmic. **Head-to-head shadow RETIRED** — vestigial because the real bar is +0.05R net, not "beat Claude"; the `claude` lane in `head_to_head.md` just stops accruing new trades (history kept). The **Phase-4 flip gate was bypassed by explicit user decision** (2026-08-26): the flip was philosophical (own the edge / stop paying for a non-decision-maker), NOT a proof mechanical beats Claude. Reversible via `PRIMARY_SOURCE="claude"`. **The edge is still UNPROVEN** — mechanical is net-negative; flipping the source didn't change that, it just stopped the spend and locked in the own-your-logic architecture.

**LATEST (2026-08-20) — WATCH tier + "always an opinion" reframe (user-driven).** User wanted "≥1 opportunity every day." Reconciled with the net-of-cost north star by splitting SURFACING from EXECUTING instead of forcing trades (new CLAUDE.md operating-discipline rule #6: _empty EXECUTION valid; empty SURFACING is a bug_). Shipped:
- **WATCH tier** (`main.py::build_watch_candidate`): when the EXECUTE lane is empty, surface the single best-available candidate (a watch-tier/gate-rejected fired signal, else an `_observation_candidate` = top-interest coin in its dominant trend). `source="watch"`, bypasses the protective gates, paper-tracked only. Rendered under "👀 Watch Candidate" in the brief. **Excluded from the edge book** — `weekly_eval.update_lifetime_stats` skips `source=="watch"` from all global/edge counters (buckets it only under `by_source["watch"]`); `generate_recent_performance` + `_load_recent_eval_details` filter it out so WATCH never shapes EXECUTE rules; head_to_head keeps a visible `watch` row but excludes it from the backing/direction diagnostics. Verified end-to-end with synthetic evals. Also hardened `_group_stats([])` to a complete zero-dict (empty group KeyError'd head_to_head).
- **`rsi_bounce_long`** added as the first WATCH-tier signal (oversold bounce, 4h; gross +0.108R/N20/100% robust but net-marginal → watch, not execute). Fires on OVERSOLD so it does NOT chase spikes.
- **Ride-the-wave long REJECTED:** `momentum_continuation_long` (enter first pullback holding above EMA20 after a breakout) built + validated → OVERFIT (train +0.66R → test −0.56R, WR 56%→15%, N~41). NOT promoted; kept as a documented rejected candidate in `historical_backtester.py`. `volume_breakout_long` still dead. **Confirms again: no validated price-pattern long catches a spike (up or down) on this universe** — WATCH tier (not a manufactured signal) is what guarantees daily long-side coverage until a predictive input (liq clusters / CVD) lands.
- **Cadence 4h→2h** on CI (`0 */2` cron) — mechanical-only so ~0 extra Claude cost; doubles coverage + eval velocity. Dedup window (2d) + hot_list expiry (48h) are time-based → still correct.
- **Git hygiene fix:** the local scan wrapper (`run_scan.sh`) + `~/.zshrc` `scan`/`eval-scan` now `git add logs/` instead of `git add -A` (was sweeping uncommitted source edits into "scan: save logs" commits).

**Done (committed 2026-07-21 `3fada87`, Phases 0-3):**
- Phase 0: prompt cleanup; `enforce_setups()` now DROPS rule-breakers (was log-only) + re-ranks.
- Phase 1: `signal_levels.py`, `mechanical_setups.py`, structural levels surfaced in `bybit_data`, `run_screener` rebuilt (mechanical-first + Claude in try/except), `format_mechanical_brief`, `PRIMARY_SOURCE` flag.
- Phase 2: `weekly_eval` tags `source`/`backtested_signal`, `by_source`/`by_signal_backed` buckets, `generate_head_to_head()` → `logs/performance/head_to_head.md`.
- Phase 3: new backtester signals (`failed_breakout`, `liquidity_sweep`, `*_stacked`), generic slow factory path (`_eval_combo`) + walk-forward (`--walkforward`). Promoted `failed_breakout_short` LIVE (4h-only).

**Done — 2026-08-02 audit (net-of-cost reality check):**
- Regime **SHORT cap** (`SHORT_CAP_BY_REGIME`, mirror of long cap) + **per-run same-direction concentration cap** (`MAX_SAME_DIRECTION_PER_RUN=2`) in `enforce_setups`. Both 07-30 loss streaks were 3× correlated shorts fired in one run.
- **Transaction cost model** in `weekly_eval` (`trade_cost_rr`): fee+slippage+funding → R via each trade's `risk_pct`; `net_rr`/`cost_rr`/`risk_pct` stamped per eval; net columns + net-of-cost verdict in `head_to_head.md`.
- **Lever #1 — longs require validated signal backing** (`LONG_REQUIRE_SIGNAL_BACKING=True`). Discretionary longs were the ENTIRE net loss (185t, 29% WR, −0.25R net). Signal-backed longs still pass in all regimes; off-by-default `ALLOW_DISCRETIONARY_LONGS_IN_RISK_ON` escape kept for future A/B.
- **KEY FINDING — no source survives costs yet.** Whole book gross −0.10R → **net −0.17R**. `signal_backed` +0.049R gross → **−0.009R net** (breakeven). Short-only book ≈ **−0.03R net**. The gross "edge" was mostly transaction cost. This reframes everything below: stop optimizing gross R; the only metric that matters now is **net-of-cost expectancy**.

**Live validated signals — SUPERSEDED 2026-09-23 (v13.0): under the unified trade model NOTHING passes the SHIP bar, every rule runs as WATCH/shadow, the EXECUTE lane is empty; only `range_reversion_short` + volume gate is surfaced (forward test #1). The paragraph below is the pre-v13 state, kept for history.** (2026-09-10 monthly re-validation): EXECUTE = `trend_pullback_short` (**4h only** — holds thin: top combo +0.037 gross/100% robust, net-negative after cost; kept until the ~Oct 8 fork-A checkpoint, then the set gets restructured in one pass), `failed_breakout_short` (**4h only** — +0.096/N=63/67%), `liquidity_sweep_long` (**BOTH TF again — the only EXECUTE long, rarely fires live**). WATCH = `rsi_bounce_long` (4h) + **NEW 2026-09-10:** `range_reversion_short` (★ +0.250/N=30/100%) and `range_reversion_long` (★ +0.196/N=23/100%, long-side coverage) — both reject→strong flips, so they need a 2nd consecutive monthly pass before EXECUTE. **REMOVED 2026-09-10:** `rsi_rejection_short` 1h (failed re-val; its 4h variant flipped ★ STRONG → candidate pending 2nd pass, pairs with the CVD fork). `macd_momentum_*` stay out (repeat flip-floppers). Full detail in CLAUDE.md glossary → "Validated signals". Mechanical is LOW-FREQUENCY (0-1 setups/scan) and short-dominant (a run with only unbacked longs delivers nothing — by design).

**Roadmap / what's next.** Items tagged _[WAIT]_ are data-gated (need ~20-30 fresh evals scored AFTER the 2026-08-02 gates — nothing to safely change on those until then); _[NOW]_ items are not blocked and can be done any time.

_[WAIT] Data-gated — let the 4h CI mechanical scans + weekly `eval-scan` accumulate:_
1. **Ongoing loop.** Mechanical scan runs every 2h on GitHub Actions + 3×/day local launchd (09:00/17:00/22:00) — **all mechanical-only as of 2026-08-26** (`PRIMARY_SOURCE="mechanical"` skips the Claude scan call everywhere; CI also has no ANTHROPIC key). **Zero Claude calls anywhere as of 2026-09-10** (delta analysis retired — zero-Claude policy). Run `eval-scan` (which `git pull --rebase`s CI-pushed setups first) weekly. **Watch the NET-of-cost verdict in `head_to_head.md`** — not gross R, not lifetime WR. NOTE (2026-08-20): a `watch` row now also appears in head_to_head — that's the WATCH-tier promotion signal (is `rsi_bounce_long`/observations net-positive enough to graduate to EXECUTE?); it is NOT part of the edge book. Lever #1's job: move whole-book net from −0.17R toward the short-only −0.03R as losing longs stop entering. Then lever #2 has to push past breakeven.
2. **Lever #2 — raise per-trade R to shrink cost-in-R.** Median risk is 3.1% of price, so fixed fees cost ~0.055R/trade — larger than the whole gross edge. Widening targets and/or entering closer to stop lowers the fraction of R the fees eat. This is the real path to +net after lever #1. **MODEL it first** on existing evals via `backtester.py` (what-if, zero tokens) — do NOT ship blind. Revisit once ~20-30 post-lever-1 evals exist.
3. **Lever #3 — early-invalidation exit (from 2026-08-02 insight grading).** Trades whose MFE stalls ≤0.25R are 56/57 losses at −0.92R (n=57). If we exit those early (~−0.3/−0.4R) instead of riding to a −1.0R full stop, the saved R is large (~+25-28R across history — potentially bigger than lever #1). Only a MANAGEMENT rule (MFE is post-entry, useless for selection). **MODEL first:** time-box the hypothesis ("MFE hasn't reached ~0.25R within first N candles → exit") in `weekly_eval`/`backtester` before shipping — confirm the early-exit beats holding net-of-cost. Highest-value lead from the insight grading.
4. ~~**Per-signal T1 + direction review**~~ **— REJECTED 2026-08-09.** The net-of-cost slice cut (below) showed T1 tuning only optimizes the *winning half* of a losing book; median MFE is 0.77R and T2@1.5R hits 13%, so the reward leg is the problem, not T1 placement. Low value. Do not revisit as a standalone lever.
5. ~~**Phase 4 — flip to mechanical-primary.**~~ **DONE 2026-08-26 (commit `8488cf7`) — but the original gate was BYPASSED.** The plan was to flip ONLY after head_to_head showed mechanical NET ≥ Claude NET over ≥20 trades each + concentration guard clear. That gate was **never met** (mechanical still net-negative, low-frequency, concentration guard not clear) — the user chose to flip anyway on a *philosophical* basis: the edge must live in our Python and we should stop paying for a shadow that isn't a decision-maker. So `PRIMARY_SOURCE="mechanical"`, the scan Claude call is gated off, and head-to-head is retired. **This does NOT mean the edge is proven** — it isn't; we're still SEARCHING per the north star. The flip just locks in the architecture + stops the spend. (`version_markers.json` cutover was NOT written since this isn't a selection-logic change to A/B — delivery simply switched from the already-shadowed mechanical source to itself.)
6. **Phase 5 — owned ML meta-filter.** scikit-learn take/skip model on `logs/evaluations/*` to replace Claude's discretion. Only after enough eval data (avoid overfitting).

_[NOW] Not data-gated — do when you want:_
7. **Signal expansion / 5th-6th signal hunt** — monthly `backtest`; promote out-of-sample winners into `_check_validated_signals` + `mechanical_setups`. **HELD candidate:** `failed_breakout_short_stacked` (Sep 10: now 100% robust on 4h, still 1h-overfit; stays held — largely duplicates `failed_breakout_short`). **Sep 10 additions routed through WATCH** (2nd-consecutive-pass rule for reject→strong flips): `range_reversion_short`/`_long` 4h; `rsi_rejection_short` 4h is the other pending candidate (★ STRONG Sep 10 after being dropped Jul 29 — also the signal the CVD slope-confirm fork pairs with). A strong long signal remains the highest-value add.

### SIGNAL-QUALITY ROADMAP (step-back review 2026-08-09) — the path past breakeven

**Diagnosis:** the system is *improving by subtraction* (PRE-gates 31% WR / −0.192R net → POST-gates 44% / −0.135R, n=82) but subtraction asymptotes at ~breakeven and can never reach profit. Root cause: **we compute lagging indicators (RSI/EMA/ADX/MACD) but do not model market STRUCTURE or LIQUIDITY** — the two things that determine where price actually reacts. Proof: **64% of stop-losses (108/168) never moved 0.5R our way** — entries are wrong *at entry*, not mismanaged. The next dollar of edge must come from a more *predictive* read, not another gate. **Method for every item below: build as a feature/signal → validate out-of-sample in `historical_backtester` (train/test + walk-forward) → promote ONLY if it survives.** Same discipline that got us from −0.23R to −0.14R, now aimed at predictiveness. All items are Python-owned (see CORE PRINCIPLE in CLAUDE.md — Claude never decides).

**META-CONCLUSION (2026-08-09, after 4 experiments this session) — price-derived mechanical signals do NOT beat costs on this universe.** Four independent tests all landed at −0.10 to −0.15R net: (1) market-structure filter (rejected, flips by TF), (2) downtrend-short filter (validated but marginal, underlying signal net-neg OOS), (3) S/R distance (real *feature* but bolted on a dead trigger = no fix), (4) NEW level-reaction reversal signal (−0.11 to −0.13R, net-positive in only 2/15 & 6/15 symbols, stable-NEGATIVE across all train/test splits). The consistency is the signal: gross ≈ breakeven, the ~0.07R taker cost is the whole gap. This is the signature of a near-efficient market (liquid USDT perps, 1h/4h) where simple price-pattern edges are arbitraged and fees decide the outcome. **Implication: more price-signal engineering is very unlikely to produce profit. Do NOT keep building signal #5/#6 by tuning price patterns.** The only forks with real upside: (A) a DIFFERENT information class — liquidation / order-flow data (the crypto-specific edge we keep naming but have NEVER tested; genuinely different info, not another price transform); (B) attack the COST — maker/limit entries (zero/neg fee) to stop fees eating a breakeven-gross book (honestly still not real edge, just less bleed); (C) accept the system is an analyst/research tool, not a money engine. **RESOLVED 2026-08-09: user chose (A) liquidation data — see fork-A item #3 below (CI collector live, backtest harness ready, data-gated ~2-4 weeks).** **UPDATE 2026-08-17:** the order-flow half of fork (A) has now been TESTED (was "never tested" above) — on FREE Binance deep history via `cvd_backtest.py`. Divergence/absorption/flow-level all dead, BUT `cvd_slope`-confirm on `rsi_rejection_short` passed the full bar (+0.11..+0.13R net 4h, robust/monotonic/OOS-stable/cross-TF) — the FIRST non-dead lever. Binance is a proxy → Bybit `cvd_collector.py` deployed to confirm on-venue (~3-4 weeks). See roadmap item #4 above for full results.

_Ranked by ROI (do top-down):_
1. ~~**Market-structure filter (BOS / CHoCH)**~~ **— PROTOTYPED & REJECTED as a universal gate (2026-08-09).** Tested a no-lookahead swing classifier (order-3 pivots, HH-HL/LH-LL → up/down/range) partitioning `trend_pullback` trades by structure-agreement, 15 symbols, both TFs. **The effect FLIPS sign between 4h and 1h** → noise, not edge: 4h short does WORST in a confirmed downtrend (−0.297R net, n=114) and BEST in a range (+0.017R, n=62); 1h is the exact opposite. A filter that reverses by timeframe is not shippable.
   - **Follow-up train/test on the one 4h-short lead (2026-08-09) — VALIDATED BUT NOT SHIPPED.** Chronological 60/40 held-out split, 15 symbols: skipping `trend_pullback_short` in an established 4h downtrend improves TEST net −0.282R→−0.163R, downtrend bucket is consistently the worst (TEST −0.383R/n=52, TRAIN −0.225R), worse in 7/12 symbols. So the effect is REAL (survives held-out, unlike the universal filter). **Not shipped for two reasons:** (a) even filtered it's still net-NEGATIVE (−0.163R) — pure subtraction on a losing signal, and subtraction has hit its ceiling; (b) **stability sweep exposed the real problem — the primary short signal is bleeding on the most recent window:** TEST net by split = 50/50 keep +0.044 / 60/40 keep −0.163 / **70/30 keep −0.555 (all −0.548 — filter does nothing, everything loses).** The most-recent ~30% is a −0.55R bloodbath (lines up with the Aug live regression; likely a risk_on/rally regime where shorts get run over — partly mitigated by `SHORT_CAP_BY_REGIME`). **Takeaway: the filter question is secondary — `trend_pullback_short` 4h is net-negative out-of-sample on recent data. Re-check its standing in the next monthly `backtest`; the real path to a positive signal is the level/liquidity work below, not more subtraction.**
2. **Real S/R & liquidity level map. — PROTOTYPED 2026-08-09: feature VALIDATED (robust OOS), but it's a feature not a fix.** Built a no-lookahead swing-cluster level map (strength = touches within 0.5 ATR) + direction-aware distance-to-nearest-strong-level (resistance overhead for shorts, support below for longs), tagged all `trend_pullback` trades, 15 symbols. **Finding (4h): entries in OPEN SPACE (>1.5 ATR from any strong level) are reliably the worst bucket — long far −0.447R/n=16, short far −0.834R/n=22 — and it HOLDS out-of-sample** (60/40 chrono split: TRAIN far −0.551R, TEST far −0.877R; all split ratios far −0.68 to −0.88R). This is the roadmap's core premise CONFIRMED: distance-to-a-real-level carries genuine predictive signal (unlike the structure filter, which flipped by TF; 1h also contradicts here, so the *filter* is 4h-specific). **BUT: (a) skipping open-space only nudges TEST net −0.376R→−0.325R (far is ~10-15% of trades); (b) KEEP (has-level) is STILL net-negative (−0.325R) and even the best in-sample bucket (4h long AT support) is only +0.016R = breakeven.** So the feature's power is on the DOWNSIDE (reliably flags bad entries) but doesn't surface a strong positive subset — because the `trend_pullback` TRIGGER is the ceiling (net-negative OOS, same as the downtrend train/test). **Conclusion: stop bolting filters onto trend_pullback. Two productive moves instead — (i) CAPTURE distance-to-level (+ structure state) as a live FEATURE stamped on setups/evals (like `interest_score`) so it's measurable live and feeds the Phase 5 ML meta-filter; (ii) build a level-ANCHORED entry signal (enter because price is reacting at a tested level + confirmation), validated fresh — not a filter on the old trigger.** Volume-profile/POC + prior day-week HL + round numbers still to add to the level map.
3. **Liquidation levels (crypto-specific edge). — FORK A CHOSEN 2026-08-09; free OI proxy TESTED = NO robust signal; real liq data untested (needs $ or forward-collection).** Reality: true historical liquidation data is NOT free — Bybit's liq feed is a real-time WS stream (forward-only, no historical endpoint), Coinglass historical is PAID. So tested the closest FREE proxy: historical Open Interest (Bybit `get_open_interest`, paginated+cached). Tagged all 4h trend_pullback trades with 1d OI-delta + price-vs-OI at entry (n=392 with coverage). **In-sample there was a coherent story (rising OI = worse, −0.22R; "new shorts" price↓+OI↑ = −0.33R) but it REVERSES out-of-sample** — every promising bucket flips sign on the held-out 40% (e.g. OI-down bucket TRAIN +0.273 → TEST −0.231; price↑OI↑ TRAIN +0.068 → TEST −0.523). Coarse OI-delta does NOT robustly separate winners. **Scope: this rules out aggregate OI-delta as a simple feature; it does NOT test the real liquidation-CLUSTER hypothesis (distance to a liq magnet), which OI-delta can't capture.** To test the real thing: (a) FREE — forward-collect Bybit's liquidation WS stream now, revisit in ~2-4 weeks; or (b) PAID — Coinglass historical API for an immediate backtest. **STATUS 2026-08-09 (current — earlier journey states are superseded, don't re-read them as live):** user chose FREE forward-collection. Repo made PUBLIC (git-history secret audit CLEAN across 603 commits: no .env/.session ever tracked, no keys/tokens) → **CI collector LIVE**: `.github/workflows/liquidation_collector.yml` chains ~5.5h jobs every 6h and uploads each run's JSONL as a 90-day **artifact** (NOT commits → no git bloat), reusing the `WG_CONF` VPN. The Mac launchd stopgap (`com.user.liqcollector.plist`) is STOPPED. `liquidation_collector.py` = data-collector only, zero trading decisions (CORE PRINCIPLE). Accepted limits: cron-jitter gaps + ToS-gray (persistent daemon on Actions); fallback if throttled = Oracle free-tier VM. **Backtest harness READY:** `liq_cluster_backtest.py` (written + smoke-tested) builds side-aware liq-cluster magnets from a trailing window (no-lookahead), tags trend_pullback trades by distance-to-nearest-DIRECTION-ALIGNED cluster (long=sell-cluster below=longs flushed / short=buy-cluster above=shorts squeezed), chrono train/test. **→ NEXT ACTION lives as the top Short-Term backlog item: run it once ~2-4 weeks of artifacts exist; promote distance-to-liq-cluster into `mechanical_setups.py` ONLY if NEAR-aligned TEST net beats ALL out-of-sample and is ≥~0, else it's the 7th empty lever → fork C.** Prior free OI-delta proxy already tested (2026-08-09) = no robust OOS signal (rules out coarse OI as a feature; does NOT test the real liq-cluster magnet). `liquidity_sweep_long` remains a crude price-only proxy until the real test runs.
   - **FIRST PASS RUN 2026-09-10 (31.3 days of artifacts, 22,014 unique events, 19 symbols — TONUSDT delisted) — INCONCLUSIVE: promotion bar NOT MET, but the strongest relative lead of any fork so far; extended ONE cycle on data-quality grounds.** Data quality was the limiter: hour-level coverage only **44%** (~14 effective days) — pybit's WS dies QUIETLY after VPN blips (zombie collector; the local daemon sat 13h silent with VPN up) and 3/14 recent CI runs died at VPN bring-up. Results (net-of-cost, trend_pullback trades, fixed 0.072R cost): **4h too thin to split** (66 tagged, near=13 → the harness's own "keep collecting" branch fired). **1h (n=346): the 0.5–1.5-ATR "NEAR an aligned cluster" ring is the best bucket** — +0.213R net full-sample vs book −0.079; holds in BOTH hi-coverage (+0.232) and lo-coverage (+0.198) windows so it is NOT a gap artifact; not symbol-concentrated; **near-ring LONGS +0.396R net / 62% WR (n=26) — the first non-dead LONG lead this universe has produced**. BUT the pre-registered bar (NEAR TEST net ≥ ~0 AND clearly > ALL) **failed** on the harness split: NEAR TRAIN +0.051 → TEST **−0.066** (vs ALL TEST −0.144: relative gap +0.078R positive, absolute negative), and the split is UNSTABLE at this n (a global time-rank split gives NEAR TEST **+0.558**; by month Aug −0.02 vs Sep +0.60) = underpowered, not proven. The **AT (≤0.5A) ring is reliably bad and largely a low-coverage artifact** (hi-cov +0.086 vs lo-cov −0.361) — if this ever promotes, it's a RING feature (avoid ≤0.5A, favor 0.5–1.5A), 1h-flavored. **DECISION: strict reading of the pre-registered rule = fork C. Recommended + taken instead: one extension — the rule assumed 2-4 weeks of REAL data and we got ~14 effective days at 44% duty. Shipped the fix (`LIQ_STALL_SECONDS` watchdog in `liquidation_collector.py` rebuilds the WS after 45 min of silence; local daemon restarted on the new code) → RE-RUN ~2026-10-08 with ~2× effective data + the same slices (`liq_cluster_deep_dive.py`, new). If the near-ring still fails the bar then, fork C for real — no second extension.** Merged dataset: `logs/liquidations/ci/` (gitignored; artifacts also expire ~Nov, so this local copy is now the canonical store — re-download recipe in the 2026-09-10 changelog entry).
   - **RE-RUN 2026-10-08 — FAIL → FORK C (closed, as pre-registered; no second extension).** Data: 88,774 unique events over 59.5 days (first pass 22,014 / 31.3), hour coverage 61% overall and **80% since the 09-10 watchdog** (the collector fix worked). **1h (n=521):** ALL −0.082, AT ≤0.5A −0.149 (n=189), NEAR 0.5–1.5A **+0.048** (n=93; first pass +0.213), FAR −0.167, no cluster −0.021. **Harness split:** NEAR TRAIN −0.060 → TEST **−0.114** vs ALL −0.071 → −0.101 → both halves of the bar fail (below zero AND not above ALL; the first pass's +0.078R relative gap is now −0.013R). **4h:** untestable again (NEAR n=4; the chrono split has TRAIN n=0 because liq data covers only the last 60 of 166 days). **Near-ring longs** +0.244 (n=46), but on data the first pass never saw (≥09-10) **+0.029 / 47% (n=30)**. **Robustness reversed:** the ring is −0.062 in high-coverage windows and +0.317 only in low-coverage ones; on all post-09-10 1h trades (n=345) the ring is −0.077 vs ALL −0.038 and "no cluster" is best (+0.174). Only the "AT ring is bad" finding held, which is subtraction only. A unified-engine version would be ~40 lines (`FILTERS` + a `DerivIndex`-style liq index in `unified_backtest.py`) but is worth at most a shadow-lane filter test, not a build. Reports: `logs/backtest_reports/liq_cluster_20261008_{1h,4h}.txt`, `liq_cluster_deep_dive_20261008.txt`.
   - **SIDE-FIX RE-RUN 2026-10-21 — FAIL, closed for good.** The 09-10 and 10-08 runs read Bybit's side backwards ("Buy" = a LONG liquidated), so they paired trades with the wrong side's clusters. Corrected and re-run under a pre-registered bar (`prereg_liq_side_fix_20261021.md`): harness 1h NEAR TEST −0.075R vs ALL −0.101R (FAIL); unified engine NEAR TEST +0.100R vs ALL +0.161R, better on TRAIN only (FAIL). Changelog 2026-10-21.
4. **Order flow: CVD + OI-delta. — TESTED 2026-08-17 on FREE Binance deep history; ONE robust flow feature found (`cvd_slope`), the FIRST non-dead lever. Now Phase-2 gated (forward-collect Bybit CVD to confirm on-venue).** Bybit has no free historical trade/CVD feed (recent-trade REST caps ~1000 trades), so tested the hypothesis on Binance USD-M monthly kline dumps (`data.binance.vision`, reachable without VPN; carry `taker_buy_base_volume` = per-bar CVD) via new `cvd_backtest.py` (research-only, zero trading decisions). Universe: the 15-symbol validation set, 4h/24mo + 1h/12mo, net-of-cost, chrono train/test + parameter sweeps. **Results:** (a) **CVD divergence standalone = DEAD** (net −0.04R, gross≈breakeven eaten by fees, long flips OOS). (b) **Absorption reversal standalone = DEAD** (every z-threshold net-negative, TRAIN≈0→TEST −0.15/−0.27, non-monotonic). (c) **per-bar taker-share *level* filter (`flow_ratio`) = REJECTED** — looked +0.09R at (k6,thr2%) but NOT robust: below-baseline at k4, negative at k9 (classic one-lucky-param overfit, same failure as OI-delta). (d) **★ CVD-SLOPE (flow-momentum) confirmation filter on `rsi_rejection_short` = PASSES the full bar** — confirm bucket net vs baseline +0.064→**+0.11..+0.13R** (4h), lifts 1h −0.073→~breakeven; **robust + MONOTONIC** across slope-thr 0.05→0.40 (edge *strengthens* with extremity), **OOS-stable** (TEST +0.24..+0.26 vs +0.14 baseline), **cross-TF consistent** (4h & 1h same direction), large N (42–64% of trades), clean confirm>baseline>contra ordering (contra reliably worst). Modest magnitude, **signal-SPECIFIC** (did nothing for `trend_pullback_short`). **Caveats before ship:** Binance-proxy not Bybit; per-symbol concentration unchecked; `rsi_rejection_short` is live-validated 1h-only. **→ Phase 2 (the justified next step): forward-collect real Bybit per-bar taker CVD (same pattern as the liq collector) → in ~3-4 weeks confirm the slope-confirm effect ON-VENUE → only then promote a slope-confirmed `rsi_rejection_short` variant into `mechanical_setups.py`.** OI-delta half already tested 2026-08-09 = no robust signal.
5. **Owned ML meta-filter (Phase 5) — AFTER 1-4.** Take/skip P(win) classifier on eval history. GIGO on today's thin features — only powerful once items 1-4 supply real inputs (dist-to-level, dist-to-liq, structure state, CVD). Tier 1 is a prerequisite, not a parallel track.

_De-prioritized (honest ROI call, 2026-08-09):_
- **Chart screenshots → Claude vision:** seductive but low ROI + violates our discipline — vision finds *textbook* shapes (widely known, rarely edgy) and is **nearly impossible to backtest cheaply** (render thousands of charts + pay per call), so you can't prove edge before shipping. Also slow/costly/token-heavy and would make Claude core (see CORE PRINCIPLE). Narrow OK-use: render OUR computed levels onto a chart as a Claude **veto/sanity** layer over a mechanical setup — a shadow experiment only, after items 1-3.
- **Digitize TA books into `knowledge/`:** lowest ROI — Claude already knows all standard TA from training; textbook patterns are common knowledge and mostly unquantified, so this adds ~zero *predictive* edge. If a book has a quantified/backtested rule, implement it in Python + validate — don't feed the prose.

**Net-of-cost slice cut (2026-08-09, 334 evals) + what shipped.** Re-ran the "which subset survives costs" cut on the fuller book. **NO slice with real n is net-positive** (only ★NET+ buckets are n=2–3 noise). Firm structural facts: longs −0.242R/29%/n=186 vs shorts −0.097R/41%/n=148 (lever #1 already gates longs); **4/4 confluence is the WORST real bucket, net −0.305R/23%/n=71** vs 3/4 −0.095R/n=237; median MFE 0.77R so T2@1.5R hits only 13%; **50% stop out and 64% of those (108/168) never reached 0.5R MFE** (wrong-entry, not targeting); 284/334 trades are `trend_pullback` (one signal, not a portfolio). **Shipped:** escalated 4/4 from demote-only → **outright refusal** (`config.REFUSE_4OF4_CONFLUENCE=True` + violation in `main.py::setup_violations`, both directions, reversible). **Strategic conclusion: no net edge exists in the current signal family and no parameter fixes it — it's a signal-QUALITY problem. Upside only via a genuinely different signal source or the Phase 5 ML meta-filter (skip the 108 dead-on-arrival trades). Stop tuning knobs.** See [[project-net-of-cost-audit]].

**Gotchas for future sessions (avoid re-learning the hard way):**
- Use `venv/bin/python` or the `scan`/`eval-scan`/`backtest` aliases — bare `python` is **Python 2** on this Mac (the aliases already use the venv).
- `failed_breakout_short` uses a STRUCTURAL stop → its signal dict carries an explicit `stop_price`, which `mechanical_setups._build_one` honors. Any future structural-stop signal must do the same (a flat `stop_atr` won't represent it).
- **Walk-forward is uninformative at 4h** — windows too sparse, everything (incl. proven live signals) shows 0/N. Use `--validate` (single split) at 4h; walk-forward needs 1h or `--wf-windows 2`.
- A new backtester signal needs a `PARAM_GRIDS` entry **with a `factory`** to be optimize/validate-able (generic slow path). A `FAST_SWEEP_MAP` entry is optional (speed only).
- A signal goes LIVE only after passing out-of-sample validation on REAL Bybit data. Never hardcode unvalidated signals into `_check_validated_signals`.
- The `backtest`/`--validate` gate tests signal FORMULAS; the head_to_head + version-segment (forward, via `eval-scan`) tests SELECTION. They answer different questions.

---

## Architecture snapshot (2026-09-10 — historical; the live tree is CLAUDE.md § Architecture)

| File | Lines | Purpose |
|---|---|---|
| `main.py` | ~360 | Orchestrator — fetch → **build mechanical setups (the only live source)** → `enforce_setups` (drops violators) → WATCH candidate if EXECUTE lane empty → deliver. Claude shadow path exists but is gated OFF behind `PRIMARY_SOURCE=="claude"` |
| `mechanical_setups.py` | ~150 | **Mechanical setup constructor** — turns fired validated signals into full setups (entry/stop/T1/T2 + deterministic rank/confidence), zero LLM |
| `signal_levels.py` | ~90 | Shared pure entry/stop/target math (drift-guarded vs backtester by `test_signal_levels.py`) |
| `config.py` | 79 | Settings: API keys, model, limits, timeframes, watchlist, momentum + regime thresholds, delta analysis |
| `fetchers/bybit_data.py` | ~475 | Bybit API: 100 tickers → scoring + hot list + regime → top 30 → multi-TF klines (incl. ADX, range_pct, MACD, SMA200) + validated signal detection (4 confirmed formulas) |
| `fetchers/telegram_reader.py` | — | Telethon: reads signal groups (currently disabled) |
| `analyzer/prompts.py` | 380 | Professional trader prompt + knowledge + tiered performance feedback + regime/streak/volume/bounce/ADX/range rules + reasoning capture |
| `analyzer/claude_client.py` | ~280 | Anthropic API wrapper with prompt caching + **extended thinking** + compact JSON + regime enforcement + effective limit computation + losing streak + drought alert + BTC trend injection + **validated signal injection** |
| `delivery/telegram_bot.py` | 160 | MD→HTML converter, smart section-based chunking, retry with backoff |
| `momentum_pulse.py` | 397 | Momentum detector + 4-tier market regime detection — runs every 2h on GitHub Actions (zero Claude tokens) |
| `weekly_eval.py` | 2087 | Evaluation engine + BE stop/partial profit model + algorithmic tiered knowledge distillation (delta analysis RETIRED 2026-09-10 — zero-Claude) |
| `quarterly_analysis.py` | 130 | RETIRED 2026-09-10 (calls the Claude API — zero-Claude policy) |
| `liquidation_collector.py` | ~150 | Fork A: Bybit liquidation-WS forward-collector (CI chained + local daemon; stall-watchdog since 2026-09-10) |
| `cvd_collector.py` | ~185 | Roadmap #4 Phase 2: per-minute Bybit taker-flow collector (CI chained; stall-watchdog since 2026-09-10) |
| `liq_cluster_backtest.py` | ~240 | Fork A harness: distance-to-liq-cluster vs outcome, chrono train/test (first pass 2026-09-10) |
| `liq_cluster_deep_dive.py` | ~120 | Fork A robustness slices (per-symbol/direction/month/coverage/alt splits) |
| `cvd_backtest.py` | ~560 | CVD/order-flow research on free Binance history (found the cvd_slope lead 2026-08-17) |
| `trade_logger.py` | 195 | CLI trade journal manager — open/close/list trades from recent setups |
| `backtester.py` | ~350 | **What-if backtester**: loads eval/setup logs, sweeps parameters (T1 distance, filters, regime limits, symbols, combos), reports expectancy/WR/PF. Zero Claude tokens. |
| `historical_backtester.py` | ~2100 | **Historical strategy backtester**: fetches Bybit klines, 18 mechanical signal rules, parameter sweep optimizer, train/test validation + robustness scoring, **walk-forward validation** (`--walkforward`), generic slow factory path for signals without a vectorized sweep. Caches data locally. Zero Claude tokens. |
| `knowledge/` (9 files) | — | Full trading knowledge base (01–08 + trading_rules) |
| `.github/workflows/` | — | GitHub Actions: pulse + mechanical scan every 2h; liq + CVD collectors as chained ~5.5h jobs every 6h (secrets via repo settings) |
| `progress.md` | — | This file — project progress tracker |

### Directory Structure

```
logs/
  briefs/         → Archived markdown briefs (one per run)
  setups/         → Structured JSON per run (symbol, entry, stop, target, model)
  evaluations/    → Scored results per run (win/loss, actual R:R, exit reason)
  trades/
    my_trades.json → Manual trade log with notes/lessons (user-edited)
  momentum/
    hot_list.json      → Active momentum-flagged coins + market regime (dynamic watchlist, 48h expiry)
    last_snapshot.json  → Previous pulse data + regime (for delta + regime transition detection)
  performance/
    lifetime_stats.json    → Layer 1: Incremental running counters incl. by_regime, by_rule_applied (backing data, not sent to Claude)
    strategic_rules.md     → Layer 2: Compact algorithmic rules + delta insights (~600-800 tokens, sent to Claude)
    recent_performance.md  → Layer 3: Rolling 4-week trade details (~800 tokens, sent to Claude)
    summary.md             → Human-readable full report (NOT sent to Claude)
    win_rate_history.json  → Persistent win rate snapshots across eval runs
    rule_registry.json     → Delta analysis registry: insight tracking, effectiveness grading, win rate snapshots
    quarterly/             → Deep analysis + delta analysis logs
  backtest_cache/          → Cached Bybit klines for historical backtesting (JSON, no expiry)
```

---

## Settings snapshot (2026-09-10 — historical; live state = config.py + CLAUDE.md § Scheduled Runs)

| Setting | Value |
|---|---|
| Model | none live — zero Claude calls since 2026-09-10 (dormant path would use `claude-sonnet-4-6`); mechanical setups carry `model="mechanical_v1"` |
| Max output tokens | 8000 (text) + 10000 (thinking) |
| Extended thinking | Enabled — reasoning in separate block, not sent to Telegram |
| Broad scan pool | 100 tickers (by turnover) |
| Pre-filter to | 30 coins (by knowledge-based interest score + watchlist + hot list; liquidity filter → ~24 real) |
| Timeframes | 15m (100 candles), 1h (100), 4h (100), 1D (210) |
| Indicators per TF | RSI(14), EMA 20/50, MACD(12,26,9), volume spike ratio, 20-candle breakout, ADX(14), range_pct |
| 1D-only indicators | SMA(200) — long-term trend filter |
| Watchlist (always included) | BTCUSDT, ETHUSDT, SOLUSDT + momentum pulse hot list |
| Momentum pulse | Every 2h on GitHub Actions (zero Claude tokens) |
| Schedule | CI pulse + mechanical scan every 2h; local launchd scan 09:00/17:00/22:00; `eval-scan` weekly (local); liq + CVD collectors chained every 6h |
| Delivery | Telegram bot (HTML formatted) |

---

## Cost Estimation (Monthly)

**As of 2026-09-10: monthly Claude cost = $0.** v12.0 removed the scan call (2026-08-26) and the zero-Claude policy retired delta analysis (2026-09-10) — the project makes no Claude API calls. Everything below is HISTORICAL reference for the dormant Claude path.

### Per Run (once/night)
| Component | Tokens | Cost (Sonnet 4.6) | Cost (Haiku 4.5) |
|---|---|---|---|
| System prompt + knowledge | ~17,000 input | $0.051 | $0.014 |
| Market data (25 coins × 4 TFs + MACD + SMA200) | ~3,800 input | $0.011 | $0.003 |
| Extended thinking (reasoning) | ~8,000-10,000 | $0.120-0.150 | $0.032-0.040 |
| Output (brief + JSON, no pre-analysis) | ~4,000-6,000 output | $0.060-0.090 | $0.016-0.024 |
| **Total per run** | **~33,000-37,000** | **~$0.24-0.30** | **~$0.07-0.08** |

### Monthly (30 runs)
| Model | Est. Cost |
|---|---|
| **Sonnet 4.6 (current)** | **$7.20-9.00/month** |
| Haiku 4.5 | $2.10-2.40/month |

_Note: Extended thinking increases per-run cost ~60% but dramatically improves output quality — Claude now thinks thoroughly in a separate block and only outputs the clean formatted brief. Previous runs often exhausted all output tokens on pre-analysis notes before producing the actual brief._

### Momentum Pulse Cost (separate from main scan)
| Resource | Per Run | Monthly (180 runs) | Cost |
|---|---|---|---|
| Bybit API | 1 call | 180 calls | $0 |
| Claude API | 0 calls | 0 | **$0** |
| Telegram | 0-1 msg | ~30-60 msgs | $0 |
| GitHub Actions | ~45 sec | ~135 min | **$0** (free tier: 2,000 min/month) |

_Prompt caching saves ~90% on system prompt for runs within 5 min, but once-nightly runs always have cold cache._

---

## Performance & Win Rate (pre-v13 history — NON-COMPARABLE; current numbers: head_to_head.md § v2 era + logs/performance/monthly/facts_<date>.md)

> **⚠️ HISTORICAL SNAPSHOT (2026-06-05, pre-v8/v9 fixes). NOT current — do not read these as today's numbers.** Kept because the stats + diagnoses below explain *why* the v7–v11 changes were made. For LIVE performance read `logs/performance/lifetime_stats.json` (backing data) and `logs/performance/summary.md` (human report); for mechanical-vs-Claude read `logs/performance/head_to_head.md`.

### Historical Stats (snapshot 2026-06-05)
| Metric | Value |
|---|---|
| Overall win rate | **29.8%** (48W / 113L) ⚠️ declining |
| Avg actual R:R | -0.20 |
| Avg predicted R:R | 2.0 |
| **Prediction gap** | **2.2R** |
| T1 hit rate | 47/161 (29%) |
| Direction accuracy (MFE ≥ 0.5R) | **61%** (99/161) |
| Avg MFE | 1.03R |
| Simulated T1 at 0.75R | **53% hit rate** |
| Simulated T1 at 1.0R | **41% hit rate** |
| Blended WR (partial profit) | 30% (18W / 42L, with 8 BE stops) |
| Blended avg R:R | -0.40 |

### By Confidence Level
| Confidence | Win Rate | Trades | Note |
|---|---|---|---|
| High | 22% (2/9) | 9 | Worse than medium — calibration issue |
| Medium | **34% (38/111)** | 111 | Best performing |
| Low | 33% (7/21) | 21 | Acceptable |

### By Model
| Model | Win Rate | Avg R:R | Trades |
|---|---|---|---|
| claude-sonnet-4-6 | **31%** | -0.19 | 149 |
| claude-haiku-4-5 | 12% | -0.25 | 8 |

### Win Rate Trajectory
| Date | Total Evaluated | Win Rate | Avg R:R |
|---|---|---|---|
| 2026-05-02 | 28 | 10.7% | -0.62 |
| 2026-05-04 | 29 | 10.3% | -0.64 |
| 2026-05-06 | 35 | 22.9% | -0.40 |
| 2026-05-07 | 37 | 27.0% | -0.34 |
| 2026-05-10 | 56 | 35.7% | -0.17 |
| 2026-05-14 | 80 | 38.8% | -0.06 |
| 2026-05-16 | 96 | 39.6% | -0.02 |
| 2026-05-19 | 101 | 37.6% | -0.06 |
| 2026-05-27 | 141 | 33.3% | -0.13 |
| 2026-05-29 | 148 | 31.8% | -0.17 |
| 2026-06-01 | 156 | 30.8% | -0.18 |
| 2026-06-05 | 161 | **29.8%** | **-0.20** |

**Win rate peaked at 43.1% (May 10) then collapsed to 29.8%. The May 21-Jun 5 losing streak (3W/52L = 6% WR) dragged cumulative from 43% to 30%. Root causes: (1) all-long setups in risk_off market, (2) regime limits only in system prompt not user content — Claude ignored them, (3) swing timeframe added unnecessary overnight risk, (4) JSON example showed predicted_rr 2.5 contradicting the 1.5 rule. v9.2 adds explicit regime enforcement in user content, effective limit computation, drops swing timeframe, and fixes the contradictory example.**

### May 22-25 Losing Streak Analysis (triggered v8 changes)

| Date | Trades | SL | BE Stop | Win | Win Rate |
|---|---|---|---|---|---|
| May 22 (2 scans) | 8 | 8 | 0 | 0 | 0% |
| May 23 | 2 | 2 | 0 | 0 | 0% |
| May 24 | 5 | 3 | 2 | 0 | 0% |
| May 25 | 5 | 3 | 1 | 1 | 20% |
| **Total** | **20** | **16** | **3** | **1** | **5%** |

**Root causes identified and fixed in v8:**
1. All 20 trades were longs in a declining market (58% declining, BTC -1.26%) — classified as "neutral" but should have been "cautious"
2. Bounces from oversold daily RSI (sub-35) labeled as "trend_pullback" instead of dead cat bounce
3. 5 setups per run despite "dangerously low volume" flagged in every brief
4. Targets at 1.6-2.0R when MFE data shows average of 1.08R — at least 4-5 trades would have won with T1 at 0.75R
5. No circuit breaker: 10+ consecutive SLs with no selectivity increase
6. Zero shorts despite >50% of coins declining — self-reinforcing anti-short loop

### Key Diagnosis
1. **Direction is right (64% reach 0.5R+ MFE)** but targets too far — execution problem, not analysis problem. v8 hard-caps predicted_rr at 1.5.
2. **High confidence is miscalibrated**: 22% WR vs medium at 34%. Flagged in strategic rules.
3. **Swing trades failing**: 25% WR (3/12), flagged to avoid. Short trades: 0% WR (0/3), but sample too small — v6 fixed the feedback loop, v8 forces shorts when >50% declining.
4. **Rank #2 outperforms #1**: 41% vs 25% WR. Ranking criteria flagged for review.
5. **T1 hit rate at 31%** but simulated backtest shows 59% at 0.75R, 46% at 1.0R — proving targets are the bottleneck. v8 hard-caps at 1.5R.
6. **Partial profit model active**: blended WR 38%, 6 BE stops instead of full losses. Data confirms the model helps but targets still need to come down.
7. **Low volume = low conviction**: when volume is absent, 5 setups means 5 losses. v8 caps at 2 setups in low-volume environments.
8. **Dead cat bounces kill longs**: post-sell-off recovery bounces (daily RSI sub-35 → 15m/1h flip bullish) are traps, not trend pullbacks. v8 adds explicit detection.

### What the eval tracks
- Overall win rate (W/L, avg R:R)
- **Blended R:R (partial profit model)**: 50% at T1 + 50% trails with BE stop → blended win rate and avg R:R
- **Breakeven stop model**: after T1 hit, stop moves to entry — trades scored as BE (0R) not full loss (-1R)
- Win rate by setup type, confidence level, rank position, **model**, timeframe, direction, **symbol**
- **Per-trade prediction vs reality table** (predicted R:R vs actual vs blended, exit reason, MFE)
- **Simulated closer-T1 backtest** — what would happen if T1 were at 0.75R and 1.0R
- **Win rate trend** per eval run with cumulative tracking + monthly trends
- **Prediction accuracy gap** (avg predicted vs avg actual R:R)
- **Direction accuracy via MFE** (% of trades reaching 0.5R favorable)
- **Per-symbol performance** — tracks which coins consistently win/lose
- **Entry timing analysis** (flags if stops hit within 2 hours)
- **Partial profit breakdown**: t1_then_t2, t1_then_be, t1_then_expire counts
- Confidence calibration, recurring failure patterns, trader notes/lessons
- **Per-regime performance** — win rate per market regime (risk_off/cautious/neutral/risk_on)
- **Per-rule-applied effectiveness** — win rate for each reasoning rule Claude cites
- **Delta analysis insight grading** — tracks which insights helped (confirmed) vs hurt (expired)
- **Post-scan validation** — logs violations of hard rules (regime limits, predicted_rr cap, etc.)
- Prescriptive rules auto-derived from `lifetime_stats.json` with specific ACTIONs

### How evaluation data reaches Claude (Tiered Knowledge Distillation)

| Layer | File | Tokens | Scales? | Purpose |
|---|---|---|---|---|
| 1. Lifetime Stats | `lifetime_stats.json` | N/A (backing data) | Grows slowly | Incremental counters incl. by_regime, by_rule_applied — O(1) update per eval |
| 2. Strategic Rules | `strategic_rules.md` | ~600-800 | **Fixed** | Algorithmic rules + delta insights from all history |
| 3. Recent Window | `recent_performance.md` | ~800 | **Fixed** (rolling) | Last 4 weeks of trade-by-trade outcomes |
| Human Report | `summary.md` | ~2K+ | Grows | Full tables for human review (NOT sent to Claude) |
| Delta Insights | Appended to `strategic_rules.md` | ~200-400 | **Fixed** | Auto-triggered every 15 new trades, grades previous insights |
| Rule Registry | `rule_registry.json` | N/A (tracking) | Grows slowly | Insight lifecycle: experimental → confirmed → expired |

**Total performance context in Claude's prompt: ~1,500-1,800 tokens** — regardless of running for 1 month or 3 years. Previous approach would grow to ~6K+ tokens after a year.

---

## Pre-Filter Scoring Logic

The Python pre-filter uses rules extracted from the knowledge base to score 50 tickers before any kline fetching:

### Hard Disqualifiers
| Rule | Threshold | Source |
|---|---|---|
| Low turnover | < $10M 24h turnover | `02_risk_management` |
| Low open interest | < $50M OI | `02_risk_management` |

### Scoring Factors
| Factor | Thresholds | Max Points | Source |
|---|---|---|---|
| Liquidity | $50M→1pt, $100M→2, $500M→3, $1B+→4 | 4 | `04_volume_analysis` |
| Price action | 1.5%→1, 3%→2, 5%→3, 10%→4, 15%+→5 | 5 | `05_crypto_specifics` |
| Funding extremes | ±0.01%→1, ±0.03%→3, ±0.05%+→5 | 5 | `04_volume_analysis`, `06_setup_playbook` |
| High OI + big move | $200M+ OI and >5% change | 2 | `04_volume_analysis` |
| Funding squeeze buildup | Extreme funding but price flat (<3%) | 3 | `06_setup_playbook` Setup 5 |
| Post-liquidation candidate | >10% move + >$200M turnover | 2 | `06_setup_playbook` Setup 6 |
| Volume acceleration | Hot list coin with >2x→+2, >5x→+4 | 4 | `momentum_pulse.py` hot list |

---

## Changelog

### 2026-12-03 — Maintainer handover; pre-register a direction control for promotion

- The paper workflow can advance the tournament even when the blend step fails (`if: !cancelled()` on the tournament and commit steps). Authenticated logs for runs `47000220859` and `47007811467` show `ConnectTimeoutError` to Bybit's public API (klines/funding and instruments-info, respectively). Run `47073883688` succeeded in both scoring steps and updated both scorecards. The reason for the intermittent connection failures is not confirmed. No workflow or frozen rule changed.
- Verified the standalone `gpt-6.1-sol` Codex model with a read-only probe using synthetic input only; the real monthly review remains due when new facts land.
- The copied Mac research stores are available on the maintainer host. Use them for re-runs, refresh the required kline windows before harness runs, and keep tracked legacy caches out of research commits.
- Registered `logs/backtest_reports/prereg_promotion_direction_control_20261203.md` before computing results. It compares each side against random entries in the same symbol and week through the unified simulator. The first read is targeted in one week; no promotion follows from this diagnostic alone.

### 2026-11-17 (night) — Stablecoin supply flows → NO on both tests; options skew recorder started

**Why:** user "go" to "start the skew recorder now and test stablecoin flows meanwhile".

**Stablecoin study** (`prereg_stablecoin_20261117.md` ae43f3e; `stablecoin_data.py` + `stablecoin_study.py` + tests 9bd2058, before results; report `stablecoin_20261117.md`). DefiLlama total USD and USDT supply, daily, row D used from D + 1; three "follow the money" features; `dvol_study.py`'s functions made reusable for it (the DVOL report reproduces identically). Test A selected `usdt_7d_1` (+0.184R fit gap) → −0.297R unseen → NO. Test B selected `usdt_7d_1` (+0.036R fit) → −0.031R unseen, PF 0.93 → NO. Residual sign recorded in the ledger: all three signal variants beat random in both halves, none near PF 1.3, unseen books long-only.

**Options skew recorder** (`options_collector.py`, `test_options_collector.py`, accc02f): every scan-keeper job runs it in the background — one Deribit `get_book_summary_by_currency` call per currency (BTC, ETH) every 15 min; deltas computed locally (Black-76); per snapshot: per-expiry ATM / 25-delta put / 25-delta call IV, 30-day ATM IV, 25-delta risk reversal and butterfly, put/call volume and OI. Raw rows go to /tmp and are folded into `logs/market/options/<CUR>_<YYYY-MM>.jsonl` before every commit. Data only; live once pushed. Unknown until the first CI run: whether Deribit answers GitHub's US runners directly (the Bybit tunnel is split, Deribit goes direct) — check `logs/market/options/` after the first keeper job; if empty, read `/tmp/options_collector.log` in the job's handover step output.

### 2026-11-17 (later) — Week 3 new input: options-implied volatility (Deribit DVOL) → NO on both tests; daily book cuts longs

**Why:** user: "just choose whichever bring us closer to our goal" (between cutting longs, a market control for the promotion readout, and week 3's input). Chosen: the new input — the only one of the three that can produce a predictive edge (discipline #3) — plus the cut the user's own rule already called for.

**DVOL study** (`prereg_dvol_20261117.md` 03d905e before code; `dvol_data.py` + `dvol_study.py` + `test_dvol_study.py` 96b077d before results; report `dvol_20261117.md`): BTC DVOL hourly from Deribit's public endpoint, one market-wide value for every coin, three features read as "fade the fear". Test A selected `dvol_z_1` (+0.170R gap on the fit half) → unseen aligned −0.176R vs all −0.118R → NO. Test B selected `vrp_z_1` (+0.002R fit) → unseen −0.224R vs random −0.056R → NO. 9 trials, nothing passed. The first run read all 34 symbols instead of the registered 29 (kept as `dvol_20261117_34sym.md`, same verdicts). Ledger: `research/new_inputs_ledger.md` week 3.

**Daily book:** `config.DAILY_DIRECTIONS = ("short",)` — the 2026-11-16 weekly review's fixed rule fired for longs (30 scored, 37 % / −0.37R). Shorts are kept by the same rule (+0.17R), but that record is the BTC decline, not a proven edge (history ≈ breakeven; see the entry below). Longs stay in the shadow lane and every readout; only the picks change. Not applied to the live keeper until pushed.

### 2026-11-17 — Cascade with a 2× stop confirmed on the 2024-25 year → NO; the 15m cascade family is closed

**Why:** user: "stops getting hit … check the flow at 4h 1h 30m then get in in 15m". A scratchpad diagnostic on the 2026-10-21 cascade data (not a study) found (a) 48% of trades stopped before T1 later reached T1 — random entries 46.5%, so stop hunts are a market feature; (b) a 2× stop with targets scaled to the new risk took the cascade from −0.110R to +0.002R vs random −0.050R (gap +0.053R), picked from 8 variants. Pre-registration `prereg_cascade_wide_stop_20261117.md` committed (335506e) before code; `cascade_confirm.py` + `test_cascade_confirm.py` committed before the run.

**Result** (2024-10-20 → 2025-10-19, 28 symbols — USUSDT had no cache): cascade n=1359 · 54.8% · **−0.024R** · PF 0.94 · 55% weeks green vs random twins n=4096 · −0.044R → gap **+0.021R** (bar +0.05R); both halves negative (H1 −0.030R, H2 −0.018R); the gap flips sign by side and half (longs H2 −0.007R, shorts H1 −0.020R). **NO.** The wider stop removes fee drag (random improves too) but the entry adds ~nothing over random — same finding as `win_rate_geometry.py`. No live change. Same day: the eval-scan's "WATCH PROMOTABLE" `trend_pullback_short` / `failed_breakout_short` and the checklist ≥ 5 "READY" line were checked against the BTC decline (6 red weeks) and history — direction, not skill (no code change).

### 2026-11-05 — Basis-tilt fade filter confirmed on the untouched 2024-25 year → NO (gap shrank +0.19R → +0.05R, long-side only, filtered book still negative); cross-venue dispersion closed

**Why:** the one lead of week two (`venue_dispersion_20261104.md`, Test A: `basis_disp_tilt_1`, +0.194R out of sample, PF 1.22). User: "lets try that and check it". Pre-registration `prereg_venue_confirm_20261104.md` committed (f57d210) before any venue series of the window was downloaded; code `venue_confirm.py` + window tag in `venue_data.py` committed (b0beeaa) before the run; report `venue_confirm_20261104.md` (+ `_rows.json`; run 2026-11-05 WIB, UTC date tag 11-04).

**Population:** the 3,687 filled live-rule trades of `orderbook_fade_20261103_trades.json` (signals 2024-10-20 → 2025-10-19, 26 symbols, current engine). Data: the three venues' series for 2024-10-01 → 2025-10-20 under tag `20241001_20251020` (all three sources reach back that far; OKX listed the ZEC perp only 2025-11-06, so ZEC has a Binance leg only; 13 series lost to DNS blips during the 2.4-hour download were left unwritten and refilled on rerun). One variant, eight checks, 1 trial.

**Result:** aligned n=513 · 58% · **−0.054R** · PF 0.87 · 28% weeks green vs all n=3682 · 54% · −0.102R → gap **+0.048R** (bar +0.05); against n=514 −0.148R. Gap ≥ 0 in both halves (H1 +0.070R, H2 +0.026R) and against is worse — the ordering replicates — but the size fell by three quarters (winner's curse on a selected variant), the filtered book stays negative, and the composition check fails: longs aligned −0.031R vs all longs −0.158R (+0.127R), shorts aligned −0.086R vs all shorts −0.025R (−0.061R). On the fit year both directions had improved; on the untouched year it is a long-side effect only, and the short side is hurt. By rule the lift lives in `liquidity_sweep_long 1h` (+0.170R) and `rsi_bounce_long` (+0.043R); every short rule is flat or worse. Checks 3 of 8 → **NO** → the lead is closed and the cross-venue dispersion input with it, per the pre-registration.

**What it means:** a Bybit perp whose premium just fell relative to Binance/OKX is a slightly better long entry for the sweep/bounce longs (the two years agree on that sign), but the effect is too small to turn a −0.16R long book green and does not generalise to shorts. Not a product. Week-two tally: dispersion filter NO, dispersion signal NO, confirmation NO. Nothing live changed; nothing pushed. Tests: `test_venue_confirm.py` (7), `test_venue_study.py` (12).

### 2026-11-04 — Cross-venue funding & basis dispersion (Bybit vs Binance vs OKX) → NO on both tests by the frozen bar; the basis-tilt filter is the first fit-selected variant to hold out of sample (+0.19R gap, both directions, 9/12 months) and missed on PF only

**Why:** week two of the new-input cadence; the user picked "cross-venue funding and basis dispersion". The engine had only ever read Bybit's own funding/OI. Pre-registration `logs/backtest_reports/prereg_venue_dispersion_20261103.md` committed (561269d) before any feature was computed; code committed (4221192) before the run; report `venue_dispersion_20261104.md` (+ `_rows.json`).

**Data (`venue_data.py` → `logs/backtest_cache/venues/`, gitignored, 29 symbols, 2025-11-01 → 2026-10-15):** Bybit funding settlements (public, interval inferred from spacing: 1h/4h/8h) + Bybit premium-index 15m kline; Binance monthly `fundingRate` + `premiumIndexKlines` 15m archives; OKX 15m swap/index candles → basis (OKX funding not used: its public history keeps ~3 months). All stored by the time they became known; `VenueIndex` answers from rows ≤ T only. The three venues' premiums agree to within ~0.5 bps on BTC (comparable definitions). USUSDT is not on OKX; AKE listed there 2026-09. The download survived a 12-hour laptop sleep (one DNS failure left unwritten and refilled on rerun).

**Features, all FADED (positive = Bybit richer than the other venues → favours a SHORT on Bybit):** `fund_disp` (Bybit − Binance last settled rate, 8h-normalised, bps), `basis_disp_z` (Bybit premium − mean of the other venues' basis per 15m bar, 7-day z), `basis_disp_tilt` (its 4h change in sd units).

**Test A (filter on the 3,531 recorded live-rule trades, 6 variants) → NO.** Selected on the fit half `basis_disp_tilt_1` (fit gap +0.088R); unseen half aligned n=135 · 66% · **+0.076R** · PF 1.22 · 85% weeks green vs all n=888 · 53% · −0.118R → gap **+0.194R**; against n=128 −0.164R. Checks 5/6: fails only PF ≥ 1.3 (1.22). Composition checked (the fade-the-book lesson): longs aligned +0.013R vs all longs −0.163R, shorts +0.207R vs −0.055R — both directions improve, in both halves; aligned beats all in 5 of 6 rules, 16 of 25 symbols, 9 of 12 months; largest same-bar cluster 3; 114 independent bets at +0.061R per bet, 95% CI −0.10 … +0.22 (includes zero); positive in OLDER/TRAIN/TEST, negative in H (n=24, −0.046R). Thresholds are monotonic (tilt 0.5 → gap +0.062R, 1.0 → +0.194R; z 0.5 → +0.095R, 1.0 → +0.177R). Funding dispersion itself adds nothing (fund_disp_1 gap +0.008R).

**Test B (signal of its own, 3 variants) → NO.** Selected `fund_disp_2`: unseen n=461 · 52% · −0.132R vs random −0.064R; the basis variants sit within 0.02R of random. The dispersion does not pick entries; it only sorts the engine's entries.

**Status:** closed under its own pre-registration (NO → closed). The basis-tilt filter is recorded as a LEAD, not a result: n=135, CI through zero, PF below bar. The honest next step is a pre-registered confirmation on the untouched 2024-10-20 → 2025-10-19 year (3,687 trades already rebuilt by `orderbook_fade_confirm.py`; needs the three venues' premium history for that year) — the user decides. Nothing live changed. Tests: `test_venue_study.py` (12).

### 2026-11-03 (later) — Fade-the-book confirmed on untouched data → NO (the lift was direction mix); crowd/top-trader positioning → NO on both tests

User: "try both: fade the book on untouched data, then something the engine has never seen." Both pre-registered and committed (42fdccc) before any result existed.

**1. Fade the book — confirmation (`prereg_orderbook_fade_20261103.md`, `orderbook_fade_confirm.py`, report `orderbook_fade_20261103.md`).** One test, one variant (`imb_2_0.1` bucket "against"), on a year nothing had touched: signals 2024-10-20 → 2025-10-19, 26 symbols (AKE/US/XPL not yet listed), 3,687 filled trades of the six live rules rebuilt by the current engine (`fetch_window` fetches a FIXED historical window into the unified cache, tag `20240701_20251019`; Binance depth for the same year added to the store, now 665 MB). Result: against n=1,058 · 56% · **−0.029R** · PF 0.93 · 44% weeks green vs all −0.101R; gap **+0.072R**, positive in both halves (H1 +0.077, H2 +0.068). Checks: n ✓, gap ≥ 0.05 ✓, both halves ✓, **net > 0 ✗**, PF ✗, weeks ✗ → **NO** (not even "REPLICATED, BELOW BAR", which needed net > 0). **Why the gap replicated anyway — it is direction mix, not the book:** 986 of the 1,058 "against" trades are shorts (a short is "against" when the book is bid-heavy, which is the normal state), and shorts lose less than longs in this year (−0.025R vs −0.157R). Within shorts the bucket is identical to the base (−0.028R vs −0.025R); within `trend_pullback_short` it is worse (−0.004R vs +0.028R). So the post-hoc cell was a disguised "shorts beat longs" — already known. The book input is closed for good; the depth data stays for reference.

**2. Positioning (`prereg_positioning_20261103.md`, `positioning_data.py`, `positioning_study.py`, report `positioning_20261103.md`).** New input the engine never had: Binance `metrics` archive (free, 5-min since 2023, 84 MB stored) — global long/short ACCOUNT ratio (the crowd, faded) and top-trader long/short POSITION ratio (followed), as 7-day z-scores and 4h tilts. Same protocol as the order-book study (Test A filter on the 3,531 recorded trades, 8 variants; Test B 4h signal with random + flipped controls, 4 variants; 12 trials). **Test A NO:** selected `glob_tilt_0.5` (fit gap +0.047R), unseen aligned −0.134R vs all −0.118R; following the top traders was +0.03/+0.05R out of sample but negative in sample (never selectable) and still loses. **Test B NO:** every variant within 0.03R of random; selected `glob_tilt_1` −0.063R, PF 0.86, 8% weeks green on the unseen half. Coverage 100% (US 92%).

Tests: `test_orderbook_fade_confirm.py` (10), `test_positioning_study.py` (9). Nothing live changed. Week-one tally of the new-input cadence: order book (filter + signal), fade-the-book confirmation, positioning (filter + signal) — all NO. Next inputs not yet tried: cross-venue funding/basis dispersion, Binance `metrics` taker ratio (fork-#4 family, closed), on-chain/exchange reserve flows (paid).

### 2026-11-03 — Order-book depth as a new input (pre-registered) → NO on both tests; "fade the book" is a post-hoc lead only

**Why:** user 2026-11-03 ("ok sure lets try that"): one new INPUT per week, graded train/test within the week, pass → shadow lane with its own clock, fail → written up and closed. The resting order book was the one public data set the engine had never read. Pre-registration `logs/backtest_reports/prereg_orderbook_20261103.md` (features, variants, bar fixed before any number was computed); report `orderbook_20261103.md`.

**Data:** Binance USDT-M `bookDepth` (one snapshot per minute since 2023; cumulative resting notional at ±0.2/1/2/3/4/5 % of mid) — a PROXY, Bybit publishes no depth history. `orderbook_data.py` downloads a year (2025-10-20 → 2026-11-02) for the 29 study symbols on Binance and keeps the snapshot AT each 15m boundary + the 15-minute mean (`logs/backtest_cache/orderbook/`, gitignored, 97 % of boundaries covered). Look-ahead-safe index (`OrderBookIndex.at` reads only snapshots ≤ T; tested).

- **Test A — the book as a filter on the six live rules** (3,531 recorded trades, 365-d harness file; aligned = bid-heavy for a long / ask-heavy for a short): selected on the fit half `tilt_1_0.1` (last-hour tilt at 1 %, +0.244R gap, n 126); on the unseen half the aligned bucket is −0.292R (n 52) vs all −0.107R — the gap reverses, PF 0.43. **NO.** Every `imb` variant also reversed: the **against** bucket (the book leaning the other way) was better than aligned on the unseen half.
- **Test B — the book as a signal of its own** (every closed 4h bar, band 2 %, live trade shape, 1-ATR stop, 0.75R/2R, random-side control): selected `tilt_0.1` (n 1,445 fit); unseen n 727, 59 %, −0.017R, PF 0.96, random −0.023R. **NO.** All four variants ≤ random + 0.03R; the flipped sign no better.
- **Post-hoc, NOT a candidate from this study:** trading AGAINST the resting book at 2 % / thr 0.1 (a short into a bid-heavy book, a long into an ask-heavy one) was positive in both halves as a filter on the live rules (+0.038R n 476 fit; +0.056R n 167 unseen, vs all −0.065 / −0.107R). It is the opposite of the pre-registered reading, one of 16 sign-variant cells, and the harness' trades are ≈ +0.075R optimistic vs live before the 11-02 parity fix. If it is to be tested, it needs its own pre-registration on data not used here (Binance depth + a Bybit kline window from before 2025-10-20) — next week's item if the user wants it.
- **Closed:** resting depth at 1–5 % as a support/resistance reading (the trading-desk sign) adds nothing to our rules and is not a signal. Tests: `test_orderbook_study.py` (11). Zero hosted-model tokens, no order API.

### 2026-11-02 — Daily book trial review; `failed_breakout_short` forward record checked (pre-registered)

**Daily book, paper trial 10-19 → 11-01:** 36 scored, 42% profitable, −0.23R/trade, −8.3R (≈ −4.2% at 0.5% risk); week 1 −9.5R, week 2 +1.1R. No case for real size; stays a paper lane. The fixed cut rule flags `short` (24 scored, −0.05R) only because shorts reached n = 20 first — longs are worse (12 scored, −0.59R). Not applied (user decides). Paper #2 had its worst week (k56 −8.7%, k91 −9.1%).

**Why the check:** `head_to_head.md` marks `failed_breakout_short` PROMOTABLE (81 forward trades, +0.275R, PF 2.03) while every backtest of it is ≈ breakeven or negative and the 10-19 replication over the same weeks failed (R-2026-10-16-1). User: "yes run that check". Pre-registered `logs/backtest_reports/prereg_fbs_check_20261102.md` before running; `fbs_check.py` → `fbs_check_20261102.md`.

- **Q1 independent bets — HOLDS:** 86 v2 rows (shadow + watch) = 62 bets (same 4h bar = one), +0.279R per bet, 95% CI [+0.07, +0.49], 4/6 weeks green.
- **Q2 vs random shorts on the same coin, ±3.5 days, same stop in ATR, same management — HOLDS:** +0.380R vs −0.125R, difference per bet +0.43R, CI [+0.23, +0.63]. At the live entry time (sensitivity, not pre-registered) +0.306 vs −0.122R; the signal beat random in 4 of 6 weeks (W42, n 20, lost).
- **Q3 parity — FAILS (37% within 0.05R):** the live rows replay exactly (100%); the engine scores the same trades higher because it enters at the 4h close (+0.03R) and sets T1/T2 from the fill instead of the setup's prices (+0.045R). A harness convention gap, not the source of the result → backlog item below.
- **Q4 selection (descriptive):** on the same coins and weeks, engine fires the live scan also took +0.333R (n 69) vs not taken +0.026R (n 204) — the live pre-filter (top 30 by interest score) appears to pick the coins where the pattern works; the fixed-universe backtests never had it. Hypothesis, found after looking.
- **Q5 history:** 365-d unified backtest (30 fixed symbols) 55.1% / −0.037R, 6/12 months positive.
- **Verdict by the pre-registered rule: NOT AN EDGE (Q3 failed).** Read honestly: the failure is a harness convention, and the forward record survives clustering and a random baseline; caveats: picked as the best of ~7 rules, six weeks of one falling market. No rule, gate or pick changed.
- **Backlog:** align `unified_backtest` with `weekly_eval` — enter at the first 15m open after the scan lag, T1/T2 from the setup's level construction (discipline #7: one trade model everywhere). → **Done the same day (below).**

**Same day — the selection hypothesis tested → FAIL; lead closed.** User: "start step 1". Pre-registered `prereg_fbs_selection_20261102.md`; `fbs_selection.py` (+ `test_fbs_selection.py`, 7 tests) rebuilds the live coin selection at every 4h close of 2025-10-01 → 2026-09-20 (the live `_ticker_interest_score` called as-is, top 30 + watchlist + momentum hot list replayed on the 4h grid; 523 of 571 coins with 4h data, median 31 coins per scan; validity gate 52/64 = 81% of the live record marked selected, gate 80%) and fires `failed_breakout_short` on every liquid coin at the live entry time.
- Selected 57.4% / **−0.015R** (n 1,253, PF 0.96, 53% weeks green) vs not selected 58.5% / −0.010R (n 1,865). Bars: quality ✗, beats random ✓ (+0.21R, CI [+0.17, +0.27]), selection ✗ (−0.005R), both halves ✗ → **FAIL**. Inside the live span the rebuilt selection points the other way (−0.04R vs +0.13R), so Q4's split was not the pre-filter.
- Reading: the pattern beats random shorts on the same coins (which lose ≈ −0.22R after costs) but only reaches breakeven. The six-week forward record (+0.28R/bet) is luck/regime. R-2026-10-16-1 graded **refuted** in `recommendations.jsonl`. No live change.

**Same day — the backtest engine now scores the trade the evaluator scores (discipline #7).** User: "lets do the engine fix". `unified_backtest.build_trades` used to enter at the open of the 15m bar at the 4h close and set T1/T2 from the fill (0.75R / target_r). Live, the scan runs at close + 2 min, `mechanical_setups` builds stop/T1/T2 from the price then (T1 = nearest structural level inside 0.75–1.0R, else 0.75R), and `weekly_eval` scores from the first 15m open at/after the scan with those fixed prices and a gap-skip rule. Changed: window from the first 15m open at/after close + `UB_SCAN_LAG_MIN` (2), levels from the price at the close via `live_targets` (the same `signal_levels` calls and the live swing-level helper), the evaluator's gap-skip (a skipped setup still blocks repeats for 2 days, as live), `trade_levels` gives the simulators the fixed levels (sweeps rebuild them from the scan price; old study dicts fall back to the previous math).
- **Measured on the live record** (`engine_parity.py`, every v2 evaluated row matched to the engine's trade on the same bar): before 338 matched, **engine − live +0.077R/trade**, 51% within 0.05R → after 328 matched, **+0.025R**, 66% within 0.05R. The rest is late scans: on rows scanned ≤ 5 min after the close (206) engine and live are equal (−0.046 vs −0.046R); rows scanned later (122, retries/old CI crons; 149 of 364 live rows were > 5 min late) lose ≈ 0.07R each because price has moved — an operational cost of late scans, not an engine error. Reports `engine_parity_20261102_{before,after}.md`.
- **Effect on the standard backtest** (30 symbols, 180 d, same cached data through both engines; `unified_20261102.md` vs `unified_20261102_old_engine.md`): all trades −0.101R → **−0.118R** (53.9% → 53.2% profitable). Per rule, ALL period: `liquidity_sweep_long` 1h −0.160 → −0.168, `trend_pullback_short` −0.073 → −0.077, `failed_breakout_short` −0.044 → −0.040, `rsi_bounce_long` −0.074 → −0.115, `range_reversion_long` −0.220 → −0.348, **`range_reversion_short` +0.250 → +0.028 (TEST +0.240 → −0.084, n 16)** — the old conventions flattered the mean-reversion rules most. Forward test #1's rule is frozen and judged on forward data only; this lowers its prior further. Nothing changed in the live scan: `mechanical_setups.EXPECTANCY`/`TEST_N` and the surface bar still come from the 2026-09-23 report (re-deriving them changes what is surfaced → user decision). The monthly fade check reads the newest `unified_*_trades.json`, i.e. this run from now on.
- Tests: `test_unified_backtest.py` (7: levels == `mechanical_setups._build_one` incl. the structural-T1 path, scan-lag window, gap-skip, fixed vs overridden levels). All other suites pass.
- Found on the way: the live pre-filter compares Bybit's `openInterest` (in **coins**) to a $50M threshold, so expensive coins fail the OI test unless watchlisted or hot, and cheap high-supply coins pass. Reproduced as-is in the study.

**Same day — pre-filter OI fix (user: "fix it").** `_ticker_interest_score` now reads `open_interest_value` (ticker `openInterestValue`, USD), carried by `get_top_movers`; the $50M disqualifier and the $200M bonus finally compare dollars to dollars. Reproduced first on live tickers: BTC `openInterest` 68,219 = $5.36B; of today's top 100, 16 coins were wrongly dropped (AAVE, AVAX, BNB, HYPE, LINK, NEAR, UNI, ZEC, …) and 14 wrongly kept with < $50M OI (ADA, ARB, XLM, WLD, AKE, BEAM, ESPORTS, JCT, Q, XPL, …). After the fix the real snapshot path selects AAVE, AVAX, BNB, HYPE, LINK, LIT, NEAR, UNI, ZEC; small coins still enter through the momentum hot list, which bypasses the filter by design. `fbs_selection.py` keeps the old behaviour explicitly (it replays the scan as it ran). Tests: new `test_interest_score.py` (6, 4 failed before the fix); all other suites pass.
- **Dated clarification for the running forward lanes:** the scanned coin universe changes from 2026-11-02 for forward test #1, the daily book, the checklist forward log and the shadow lane. A bug fix, not a rule change; rules are untouched. Readouts can split at this date if a lane's numbers move.

### 2026-10-26 — Forward paper tournament (pre-registered; shakedown from the 10-25 close, counted from 11-02)

**Why (user):** asked whether a Go bot with Discord bot-to-bot messaging could search for the best strategy. Answered no — the bottleneck is clean data, not compute: the best of N no-edge strategies over 4 years reaches Sharpe 1.54 at N = 114, 2.15 at 10,000, 2.63 at 1,000,000 (`edge_search.sharpe_bar`); the holdout is spent; a Go engine would be a second trade model. Proposed instead: run many frozen candidates forward at once. User: entrants as proposed, two stages 13 + 26 weeks, daily book kept as a paper lane; "yes" to build.

- **Measured before the design:** a no-edge book at 10% vol passes paper #3's 6-month bar 23% of the time; at least one of 10 independent such books 93% (Monte Carlo). ⇒ stage 1 selects, stage 2 judges on unseen days.
- **Pre-registered** `logs/backtest_reports/prereg_tournament_20261026.md`: entrants = the four sleeves of `volman_combo_4_sleeves` alone (`xs_mom_28d_skip0_10pct`, `new_listing_short_d1_h60_btc`, `volman_btc_sma50_long`, `xs_carry_7d_20pct`) × frozen 20%-vol scale × 0.5; controls = the momentum book with a sha256 random ranking (seeds 1–3). Stage 1 (2026-11-02 → 2027-01-31): KILL at DD > 15%; ≤ 2 picks with net > 0 and Sharpe above every control (`selection.json`, written once). Stage 2 (2027-02-01 → 2027-08-01): one-sided t-test of the daily mean, Holm at 5% (Sharpe ≥ 2.33 alone / 2.78 as the better of two over 182 days); power stated up front (true Sharpe 1.0 / 1.5 / 2.0 → 17.5% / 28.3% / 40.9% alone).
- **`tournament_paper.py`** (`run`, `status`): reuses paper #3's `blend_live` download when it ends today and every listed symbol has both files (else `blend_paper.fetch_live`, no partial book), records `logs/tournament/weights_<day>.json` (all lanes, one file), scores with the `run_weights` accounting (asserted), rewrites `table.md` on every run with the own-clock lanes (paper #2 k56/k91, paper #3, daily book and checklist ≥ 5 at 0.5% risk per trade by signal week), Telegram when a Mon–Sun week completes, an entrant is killed, or stage 1 closes. Code fingerprinted (`FROZEN_CODE`: paper #3's frozen functions + the data path + the lane code); `paper #3` itself is untouched.
- **Deviation from the plan, stated:** the table is its own Monday message, not a section of `weekly_review.py` — the scan keeper runs the review before it dispatches the paper tests, so the review would miss Sunday.
- **CI:** a step in `.github/workflows/blend_paper.yml` after paper #3 (`if: !cancelled()`, so either step runs if the other failed; the commit step adds whichever output folder exists); `anthropic` added to pip (imported by `weekly_eval`, never called).
- Tests: new `test_tournament_paper.py` (10: frozen code = the blend's sleeves, record → score → idempotent, cache reuse vs partial/stale download, window = full history for every lane incl. an uptrending BTC, random controls reproducible + same book shape, stage-1 kill + selection + written once, stage-2 Holm, lane status through the stages, table + Telegram only on week end, per-trade R → account %). `test_blend_paper.py` still 7/7.

### 2026-10-25 (4) — Forward paper test #3: the 4-sleeve blend at 10% volatility (live from the 10-25 close)

**Why (user):** "yes build the paper test" (recommended after the holdout near-miss, changelog (3)).

- **Pre-registered** `logs/backtest_reports/prereg_blend_paper_20261025.md` before the first paper position: the frozen `edge_search` variant `volman_combo_4_sleeves` × 0.5 of its DISCOVERY 20%-vol scale (1.039297 → 0.5196 = 10% vol); weights at every UTC daily close, held over the next day; same costs/funding accounting as the search (asserted against `edge_search.run_weights` every run). Bar: KILL at DD > 15% or 4 red months in a row; after 6 full months (Nov 2026 – Apr 2027) PASS = net > 0, ≥ 4/6 months green, Sharpe ≥ 0.75, DD ≤ 12.5%; FAIL = net ≤ 0 or Sharpe < 0.25; else extend to 12 months.
- **`blend_paper.py`** (`run`, `status`): fetches the last 200 days of daily bars + funding for every trading crypto perp + any held symbol (a failed symbol aborts the run — no partial book), records `logs/blend_paper/weights_<day>.json` for every closed day not yet recorded (≤ 7 back, each from data cut at that day, lateness stamped), appends `scores.jsonl`, rewrites `scorecard.md` + `latest_weights.md`, and sends Telegram only when a Mon–Sun week or a month completes. The code the book runs is fingerprinted (`FROZEN_CODE`); a run refuses if it changed. `edge_search.Panel` gained `start=` / `cache=` for the recent window.
- **Checks before launch:** a 150–250-day window reproduces the full-history weights exactly at 2024-12-31, 2025-09-14 and 2026-10-24 (max |diff| 3e-15); live smoke run on Bybit (scratch folder): 517 symbols in 3 min, 47 positions for 10-24, identical to the full-history book (max |diff| 5e-11).
- **CI:** `.github/workflows/blend_paper.yml` (00:40 / 02:40 / 07:25 UTC + dispatch from `scan_keeper.yml` after the 00:00 close; concurrency group; same split-tunnel VPN), added to `collector_health.yml`.
- Tests: new `test_blend_paper.py` (7: frozen code, record → score → idempotent, window = full history, failed symbol aborts, backfill cap, bar status, Telegram only on week/month end). All suites pass.

### 2026-10-25 (3) — Edge search with a locked holdout: 114 variants, best blend FAILS the holdout on drawdown by 0.6 pt

**Why (user):** "I have turned on the VPN … if you are a trader who trades for a living, keep finding another strategy to profit monthly until you find it."

- **Protocol** (`prereg_edge_search_20261025.md`, committed before any result): unlimited ideas on DISCOVERY (first bar → 2024-12-31; the panel is cut at load), every variant logged in `edge_search_ledger.jsonl`, finalist Sharpe bar max(1, √(2 ln N)/√years) rising with N, plus ≥ 60% green months, ≥ 3 of 4 years up and none below −10%, DD ≤ 25% at 20% vol, alpha t ≥ 2. HOLDOUT 2025-01-01 → 2026-10-24 read once by `edge_search.py confirm`, which refuses unless `edge_finalists.json` is committed.
- **Data** (`edge_data.py`): every Bybit USDT perp ever listed — 517 trading + 309 delisted with history (Bybit serves delisted klines/funding/OI when the request names a window inside their life), crypto only, daily bars + every funding settlement + daily open interest, 2020-03 → 2026-10-24. Point-in-time universe: listed ≥ 30 d, 30-day median turnover ≥ $5M. Costs: taker + slippage tiered by liquidity (0.03 / 0.06 / 0.12%), actual funding.
- **DISCOVERY (5 rounds, 114 variants, 0 finalists):** single strategies all far from the bar — funding carry L/S ~0.6–1.0 Sharpe (59–67% green months), BTC trend 1.1, new-listing short (BTC-hedged) 0.3–0.6, XS momentum ≤ 0.63; open-interest signals (growth, OI per turnover, crowding) all ≤ 0.11. **XS momentum with the paper test's lookbacks (56/91 d) made ≈ nothing in 2021-10 → 2024 (Sharpe ≈ 0.1, 2022 −32..−45% at 20% vol)** — paper test #2's strong backtest is a 2025–26 result. Best: equal-risk blends of uncorrelated sleeves (BTC trend vol-managed + carry 7d + momentum 28d + hedged new-listing short): Sharpe 1.55–1.64 vs bar 1.71, 62% green months, but 2022 −22% and DD 46%. A scoring flaw was fixed on the way (a blend was judged from before all its sleeves traded — stricter after the fix).
- **User waiver (recorded in `edge_finalists.json` before the run):** the two best blends sent to the holdout with the Sharpe / worst-year / drawdown finalist conditions waived; the holdout PASS rule unchanged.
- **HOLDOUT (`edge_holdout_20261025.md`): both FAIL on drawdown only.** `volman_combo_4_sleeves`: +35% at 20% vol over 22 months, Sharpe 0.89, 14/22 months green, worst month −8.7%, DD 25.6% (limit 25%; Jul → Oct 2025). `combo_5_sleeves_with_harvest`: Sharpe 0.90, 17/22 green, DD 50%. Market: BTC −14%. Sleeves swapped roles out of sample: momentum 28d +1.70 Sharpe, carry −0.80. **The holdout is spent** — any next step is a forward paper test.
- Tests: `test_edge_search.py` (9: booking, delisting exit, weekly hold, legs, listing short, rising bar, the load-time cut incl. funding and OI, confirm refusal, finalist bar). All pass.

### 2026-10-25 (2) — Daily trader's playbook study: 11 classic strategies → all NO

**Why (user):** "forget what we have built … you are a daily trader and the goal is profit, monthly … backtest multiple strategies, ideas and setups with old Bybit data and see which one is profitable."

- **Pre-registered** (`logs/backtest_reports/prereg_playbook_20261025.md`, committed before the run): 11 textbook strategies on the 15 majors' cached Bybit 4h bars + funding, 2023-10-21 → 2026-10-19; TRAIN = first 60% of days, TEST = 2025-08-07 → 2026-10-19 (438 days). Taker 0.055% + 0.03% slippage on every fill, actual funding, 4h mark-to-market. PASS = net > 0 on both halves, TEST Sharpe ≥ 1, **≥ 60% of TEST months green** (the user's goal), DD ≤ 25% at 20% vol, and beats 18/20 random-entry runs (event rules) or positive alpha (position rules). The VPN was down, so no fresh fetch — the 3-year cache is the only long history on disk.
- **Result (`playbook_study.py` → `playbook_20261025.md`): 0 PASS, 0 CANDIDATE, 11 NO.** TEST net / Sharpe / green months: A1 30-day momentum L/S +14.5% / 0.28 / 8 of 15 (the closest: positive both halves, alpha +5%/y, but 53% green months); A2 momentum long/flat −9.8%; A3 Turtle −1.3%; B1 Connors RSI(2) +0.3% (TRAIN −37%); B2 daily cross-sectional reversal −103%; B3 fade 4h 3σ moves −27%; C1 volatility breakout −26%; C2 opening-range breakout −65%; C3 session seasonality −77% (the best TRAIN session, 20:00 UTC, t 2.35, did nothing on TEST); C4 CME-gap fill +2.7% (TRAIN −19%); D1 funding extremes −9.5%. References: BTC buy & hold −28%, equal-weight 15 −34%, delta-neutral BTC/ETH carry −1.0% on TEST (funding was low in 2026).
- **Before costs nothing passes either** (informational table): the best TEST gross Sharpe is 0.68 (C1, which lost 64% gross on TRAIN). Costs decide the intraday rules (C1–C3 and B2 paid 55–75% of capital on TEST), but cheaper execution would not have rescued any of them.
- **Correction after the run, stated in the report:** the registered fill rule skipped any day whose 4h bar crossed both triggers. For the opening-range breakout that bar is always a stopped-out loss (the stop is the other side of the range), so skipping dropped 1,299 losers (8% of trades) and turned −64% / −65% into an apparent +41% / +19%. The study books those bars conservatively (C2: the stop-out; C1: the side that loses more unless the bar's open settles it); the registered numbers are printed for the record. Verdicts are NO either way.
- **Reading:** together with the ~12 earlier studies, classic single-strategy trading on these coins did not make money month after month over the last 14 months, with or without fees. The one live line that cleared a pre-registered bar is still paper test #2 (weekly cross-sectional momentum). Caveats: 15 survivor coins, 3 years, a TEST window that was a falling market.
- Tests: new `test_playbook_study.py` (9: booking = trade net, turnover + funding, fills on gaps and two-sided bars, bracket stop-first, no look-ahead in the momentum weights, month counting, the verdict rule). All pass.

### 2026-10-25 — Daily book week 1 read; crypto-only scan; gap-skipped picks labelled

**Why (user):** Sunday check-in "how was our experiment going", then "yes make that fixes … we can keep it" (keep the cut rule as written until the 2026-11-02 review).

- **Week 1 (10-19 → 10-25, read Sunday, 13 of 21 picks scored):** 23% profitable, **−0.57R/trade, −7.5R** (≈ −3.7% at 0.5% risk); shorts 10 at −0.40R, longs 3 at −1.16R (one bet: BTC/OP/SOL `liquidity_sweep_long` on the same 4h bar). All 72 gated candidates of the week: 43% / −0.28R (shorts −0.02R, n 41; longs −0.62R, n 31; `liquidity_sweep_long` −0.81R, n 25). Picks did worse than the skipped candidates (−0.21R). No cut flag (longs 3/20, shorts 10/20). Checklist score ≥ 5: 6 scored, −0.71R vs all −0.40R. Forward test #1: n = 4 (3 green, +0.13R), pace 1.5/week → ≈ 18 at the 12-31 expiry. Paper #2: 2/26 weeks, both books green (k56 +3.6%, k91 +4.4%). Scan keeper 38/38 closes.
- **Crypto-only scan** (`config.SCAN_EXCLUDE_SYMBOL_TYPES` / `SCAN_EXCLUDE_SYMBOLS`, `BybitFetcher.get_non_crypto_symbols` + `_drop_non_crypto`, `unified_backtest.auto_universe(exclude=)`): tokenized stock/ETF/commodity/forex perps (Bybit `symbolType`) and pegged tokens are dropped from the ticker pool and the hot list before scoring, and from the backtest's auto universe (parity, discipline #7). Found because the book picked SKHYNIXUSDT (stock, −0.21R) and KORUUSDT (3x ETF). Live check: 291 flagged, 15 in the top 100 by turnover (SOXL, SPY, MSTR, XAU, CL …). 20 of 264 v2-era candidates had been non-crypto (45% / −0.26R vs crypto 51% / −0.11R). A failed instruments-info call keeps the scan running with only the pegged list (warning logged). Changes the daily book's candidate pool from 10-25 on (a measurement repair, same class as the 2026-10-04 parity fix); forward test #1's rule, gate, entry and management are untouched.
- **Weekly review:** picks with any no-trade eval status (`gap_skipped`, `invalid_levels`, `no_data`, `not_triggered`) are labelled as such (`weekly_review.NO_TRADE_LABELS`) — WLFIUSDT (10-19) had read "still inside its 2-day window" for 6 days.
- Tests: new `test_crypto_universe.py` (3), `test_daily_book.py` weekly-review test extended (gap-skipped). All suites pass.

### 2026-10-21 (6) — Readouts switched to the quality yardstick

**Why (user):** "yeah fix the two loose ends" — the automated readouts still printed the 70% band, and the day's work was uncommitted.

- `config.py`: `QUALITY_MIN_TRADES` 30 / `QUALITY_MIN_PF` 1.3 / `QUALITY_MIN_GREEN_WEEKS_PCT` 55 / `QUALITY_RANDOM_MARGIN_R` 0.05; `HIT_RATE_TARGET_PCT` / `HIT_RATE_MIN_TRADES` removed (forward test #1 keeps its own copy in `monthly_review.FT1`).
- `monthly_review.py`: the hit-rate band → **quality band** on the last 30 surfaced trades (GREEN net > 0 + PF ≥ 1.3 + ≥ 55% green weeks · OK net > 0 · YELLOW net ≤ 0 once · RED twice, or net < 0 at 95%); facts goal line; the reviewer prompt (`prompts/monthly_review.md`).
- `weekly_eval.py`: `_group_stats` gains `green_weeks_pct`; head-to-head header, v2-era tables (net R first, PF, weeks green, profitable% reported), VERDICT tail and WATCH→EXECUTE promotion use the quality bar. **Found while switching:** the promotion table mixed eras — 20 of `trend_pullback_short`'s 64 rows were pre-v13 watch rows (retired evaluator, not comparable). Under the new bar that mix would have printed "✅ WATCH PROMOTABLE"; restricted to v2-era rows it reads +0.145R, PF 1.45, 40% weeks green (28 independent bets, 95% CI −0.17..+0.42R) → below bar. Nothing is promotable.
- `delivery/telegram_bot.py`: the watch note names the quality bar.
- Tests: `test_monthly_review.py` band test rewritten for the quality band (GREEN / OK on PF / OK on lumpy weeks / YELLOW / RED twice / RED at 95% / last-30 window). All suites pass.

### 2026-10-21 (5) — Yardstick switched to quality; "let winners run" on score ≥ 5 → NO (both variants)

**Why (user):** "are you sure we are not checking all of the strategy in the wrong way? … quality is more important than quantity … we don't need a 70% win rate, even 60/50 is fine … I think we are kinda spiraling." Diagnosis agreed: the code is sound (reproduction checks, random entries ≈ −cost, some things do pass), but every per-trade test since 09-23 used one trade shape built for the ≥ 70% bar (50% off at 0.75R, BE, target ≤ 2R, 1–2 days; the management sweep only tried T1 0.5–1R / T2 1.5–2R and picked by hit rate). User: "yeah let's try that."

**(1) Yardstick (user decision):** for new work, net R/trade > 0, PF ≥ 1.3, ≥ 55% green weeks, ≥ random + 0.05R in backtests; win rate and drawdown reported, not gated (CLAUDE.md § THE SUCCESS METRIC). Running pre-registered tests keep their own rules. The code readouts that still print the 70% band (monthly review band, `weekly_eval` VERDICT) are unchanged for now.

**(2) Study:** `quality_study.py`, bar `prereg_quality_20261021.md`, report `quality_20261021.md`. Score ≥ 5 candidates of the 365-day run (693 of 3,923 trades, 2025-11-15 → 2026-10-13), same limit entry and stop; M0 = today's shape (reproduced all 3,923 recorded results exactly); Q1 = 2 × ATR(4h) trailing stop, no partial, ≤ 7 days; Q2 = 3R bracket, no partial, ≤ 7 days; 3 random twins per trade. `trade_sim` gained `target_1=None` and `trail_dist` (off by default; tests added).

| score ≥ 5, pooled | win % | net R | PF | weeks green | max DD | periods > 0 | random twins |
|---|---|---|---|---|---|---|---|
| M0 today's shape | 61% | +0.067 | 1.18 | 56% | 24R | 4/4 (TRAIN +0.004, TEST +0.020) | – |
| Q1 trailing | 35% | +0.063 | 1.11 | 50% | 45R | 1/4 | −0.029 |
| Q2 3R bracket | 33% | +0.136 | 1.19 | 46% | 86R | 2/4 | −0.062 |

**Verdict: both NO.** Q2's average is double M0's and +0.20R above random, but it is all trending-market money: OLDER +0.425R and H +0.517R, TRAIN −0.141R and TEST −0.111R (six months of losses in between). Shorts carry it (Q2 shorts +0.210R n 450; longs −0.002R). Letting winners run on these candidates amplifies the market regime rather than adding steady quality; today's shape on score ≥ 5 stays the steadiest variant but also misses the new bar (PF 1.18 < 1.3). No live change.

### 2026-10-21 (4) — Top-down cascade (4h flow → 1h confirms → 30m liquidity sweep → 15m entry) → NO

**Why (user):** "for 4h the purpose is to find the pattern or the flow, 1h is refine or confirmation for the 4h, the 30m is to find the liquidity and 15m is for the entry — is that how our current system works?" It is not (each live rule fires on one timeframe and enters at the next 15m open; no 30m anywhere). User: "run it."

**Study:** `cascade_study.py`, bar `logs/backtest_reports/prereg_cascade_20261021.md` (written before the code), report `cascade_20261021.md`. 4h EMA20/50 flow, 1h agrees, a 30m sweep of the 20-bar low (long; high for short) by ≥ 0.15 ATR, reclaimed with a ≥ 50% wick, then a 15m close beyond the prior 4 bars' extreme within 2 h (invalidated if the stop trades first), stop beyond the sweep wick (floor 0.5 × 30m ATR), T2 2R, 1-day window, harness trade model. 33 symbols (XPLUSDT has no full 15m cache), the 365-day caches, 30m bars built from 15m; four periods; 3 random twins per setup with the same entry.

**Result: NO, on 1,477 trades.** OLDER 52.6% / −0.122R (n 557; random −0.107R) · TRAIN 54.9% / −0.120R (n 479; random −0.103R) · TEST 56.9% / −0.074R (n 325; random −0.097R) · H 52.6% / −0.115R (n 116; random −0.101R). Negative in every period for both longs and shorts, and no better than random entries handled the same way. The next-15m-open diagnostic is worse still (−0.13 to −0.39R): the 15m trigger improves any entry about equally, signal or random, which is geometry rather than information. 1,384 of 3,424 setups were invalidated: price ran through the swept low within 2 hours before any 15m trigger, so most 30m sweeps were not the turn. No live change.

### 2026-10-21 (3) — Checklist "score ≥ 5": confirmation on older data + forward log live

**Why (user):** "yes go for both" — (1) confirm the post-hoc lead on data no study had touched, (2) start logging the score on every live candidate now so a forward clock runs.

**(2) Forward log (live, instrumentation only).** `checklist.py` = the one implementation, shared by `checklist_study.py` and the scan; `main._stamp_checklist` stamps `checklist` {version, t_ms, score, points, derivs_ok} on every candidate after the lanes are split (two public calls per candidate: `BybitFetcher.get_recent_derivs`); the fetcher keeps each scan's closed bars (`BybitFetcher.closed`). `weekly_eval.py` copies it to eval rows; the Monday review prints "Checklist forward test" (score ≥ 5 vs all; READY at 30 scored high-score candidates with net > 0 and above all). `select_daily_picks` does not read it. Parity: the live stamp on a scan-sized window (300 4h / 300 1h / 210 daily bars) equals the study's points on the full cache for 40 of 40 sampled trades (`test_checklist.py`). Any failure leaves the candidate unstamped; the scan is unaffected.

**(1) Confirmation:** bar `prereg_checklist_confirm_20261021.md`; `unified_backtest.py --days 365` on the 34 symbols (outputs renamed `unified_20261021_365d*` so the fade check ignores them); `python checklist_study.py --confirm` scores signals 2025-11-15 → 2026-03-26 → 1,549 live-rule trades; valid (funding/OI on 100%, reproduction 99.9–100%). Report `checklist_confirm_20261021.md`.
- **Primary — score ≥ 5: PASS.** n 286 · 61.9% · **+0.137R** vs all candidates 54.3% / −0.050R (bar: n ≥ 30, net > 0, ≥ all + 0.05R).
- **Secondary — `liquidity_sweep_long` 1h at score ≥ 5: FAIL** (49.2% / −0.174R, n 59 vs −0.124R) — the rule that carried the post-hoc lead did not hold here.
- Across the four periods score ≥ 5 is positive every time: TRAIN +0.050R (171), TEST +0.045R (125), holdout +0.142R (47), older +0.137R (286) ≈ **62% / +0.095R over 629 trades**. But WHICH side carries it flips: Mar–Oct 2026 longs (liquidity sweep), Nov 2025–Mar 2026 shorts (`trend_pullback_short` 65.4% / +0.241R, n 185; longs ≥ 5 −0.184R, n 62). By month (older window) 3 of 5 positive (Dec −0.104R, Mar −0.168R). Below the ≥ 70% hit-rate bar; the daily book is judged on its weekly numbers.
- **Decision (as pre-registered):** "score ≥ 5" is the candidate selector for the daily book, **gated on the forward log** (≥ 30 scored live candidates with score ≥ 5, net > 0 and above all → the user decides whether `select_daily_picks` ranks by it). Nothing in the live picks changed today.

### 2026-10-21 (2) — The trader's checklist (4h/1h trend, S/D zones, trendlines, MA200, Orion-style numbers) → no live change; one post-hoc lead

**Why (user):** "usually how people play is they look at the 4h, 1h trendline and then enter on the 15m … look at supply and demand and the price movement based on MA200, and I want to automate this … [the Orion-style information] should be used by our system, I don't want to filter it manually." Then: "go ahead, test it first."

**Study:** `checklist_study.py`, bar `logs/backtest_reports/prereg_checklist_20261021.md` (written before the code), report `logs/backtest_reports/checklist_20261021.md`. A 9-point checklist with signs fixed by trading logic (trend_4h, trend_1h, ma200_d, sd_zone, trendline, btc_4h, funding against the crowd, oi_trapped, volume ≥ 1.5×). Supply/demand zones and trendlines are new mechanical detectors (definitions in the pre-registration). Reproduction check vs the harness's recorded fields: 99.8–100%. Data: the 1,884 live-rule trades (TRAIN < 07-20 ≤ TEST < 09-24) plus an **untouched holdout H** = the six live rules' 292 signals 2026-09-24 → 10-19 (funding/OI fetched fresh).

**Arm A (score picks our candidates, N = 4 = TRAIN 75th percentile): BETTER-BUT-NEGATIVE.** Pick vs all: TRAIN 62.3% / +0.079R vs −0.054R; TEST 54.9% / **−0.103R** vs −0.116R; H 58.6% / +0.028R vs −0.108R; ρ(score, net) +0.119 / +0.015 / +0.119. Fails on TEST net ≤ 0. Single items flip between periods as before (trend_4h and btc_4h help on TRAIN and H, hurt on TEST).

**Arm B (the method on its own: 4h + 1h trend + MA200 + zone or trendline + score ≥ 6, 15m trigger entry, 30 symbols): NO.** TRAIN 63.1% / +0.047R (n 157), TEST 55.7% / −0.090R (n 131) vs random twins −0.073R, H 50.0% / −0.177R (n 24). Next-open entry (diagnostic) TEST +0.083R but H −0.186R.

**Post-hoc lead (NOT judged; the threshold was picked after seeing the table):** score ≥ 5 is positive in all three periods — TRAIN 60.8% / +0.050R (n 171), TEST 62.4% / +0.045R (n 125), H 63.8% / +0.142R (n 47) — carried by `liquidity_sweep_long` 1h at score ≥ 5: 62.5% / +0.081R, 66.1% / +0.106R, 79.2% / +0.295R (n 64 / 56 / 24). Shorts at ≥ 5 are ~flat. It needs its own pre-registered test on data not used here (an older untouched period via a longer unified run, and/or forward) before anything changes.

### 2026-10-21 — Liquidation-cluster test re-run with the side corrected → FAIL (fork A closed for good)

**Why (user):** "have we also checked the liquidity grab of the market, at least BTC, and the supply and demand of each coin?" → the one open thread was fork A, closed 2026-10-08 on a harness that read Bybit's liquidation side backwards (found 2026-10-19). User: "let's do number 1 first."

**Bar first:** `logs/backtest_reports/prereg_liq_side_fix_20261021.md`, written after only an exact reproduction of the 10-08 run with the old code. Part A = the legacy harness, identical parameters, only the side flipped; Part B = the same cluster tag on the unified engine's trades (the promotion path). `liq_cluster_backtest.py` now reads `"Buy"` = long liquidated; `--flip-side` (and `nearest_aligned(flip=True)`) reproduces the old pairing as a control — it matches `liq_cluster_20261008_1h.txt` to the trade.

**Part A (1h, 521 trend_pullback trades, harness split): FAIL.** NEAR-aligned (≤1.5 ATR) TRAIN −0.054R (n 107) → TEST **−0.075R** (n 80) vs ALL −0.071 → −0.101: below zero and only +0.026R above ALL (bar: ≥0 and ≥ +0.05R). Buckets: at −0.088 (78), near ring −0.045 (109), far −0.155 (180), no cluster −0.019 (154). 4h untestable again (TRAIN n = 0); all-period NEAR-aligned −0.005R (n 95) vs no cluster −0.235R (n 62), but the AT ring is +0.405R in high-coverage windows and −0.630R in low-coverage ones. Reports: `liq_cluster_20261021_sidefix_{1h,4h}.txt`, `liq_cluster_deep_dive_20261021_sidefix.txt`.

**Part B (unified engine, `liq_cluster_unified.py`): FAIL.** 314 live-rule trades from `unified_20261016_cvd_trades.json` inside liquidation coverage (2026-08-11 → 10-08; TEST from 09-14). ALL TRAIN 49.5% / −0.197R (186) → TEST 66.4% / +0.161R (128); NEAR-aligned TRAIN 54.4% / −0.105R (114) → TEST 65.0% / **+0.100R** (100). Better than ALL on TRAIN, worse on TEST: the halves disagree, as in every filter study since 09-23. 68% of trades sit within 1.5 ATR of an aligned cluster, so the cut barely separates. Report: `liq_cluster_unified_20261021.md`.

**Not judged (post-hoc, ~16 slices, expect false positives):** `failed_breakout_short` near a short-liquidation cluster 75% / +0.364R (n 28) vs rest 30% / −0.240R (n 10); shorts near +0.108R (50) vs rest −0.227R (35). A sweep of the highs that liquidates shorts and then fails is a coherent liquidity-grab story, but it is one slice of many on n = 28, and `failed_breakout_short` itself failed replication 10-19. Testing it would need fresh data: the scan keeper's collector keeps only hourly totals without prices (`liq_hourly.json`), so no raw prints exist after 2026-10-08.

**Decision (as pre-registered): fork A closed for good, no further extension.** Still open: `liq_fade_backtest.py` with the stop anchored on the right extreme (backlog).

### 2026-10-20 (3) — Indicator study (MA200, Bollinger, Accumulation/Distribution) → no live change

**Why (user):** "is it possible to use indicators on this scan, like MA200, Bollinger, distribution/accumulation?" — then "run the indicator test now."

**Study:** `indicator_study.py`, bar `logs/backtest_reports/prereg_indicators_20261020.md` (written before the code), report `logs/backtest_reports/indicators_20261020.md`. Offline: harness caches (4h/1h/15m) + the xs daily cache for the daily MA200; indicators read on closed bars at the signal close. Definitions: MA200 daily / 4h; Bollinger 20 × 2σ — stretch (%B for shorts, 1 − %B for longs) and width percentile over 120 bars; Chaikin A/D line and OBV, 10-bar change read against the trade.

**Part A (6 judged filters, bucket chosen on TRAIN n ≥ 50, read on TEST ≥ 2026-07-20):** `ma200_d` with → HELPS-BUT-NEGATIVE (TRAIN +0.092R n 419, TEST −0.103R n 307); `ma200_4h` with → NO (TEST −0.119R = baseline); `bb_stretch` > 1.0 → HELPS-BUT-NEGATIVE (TRAIN +0.089R n 178, TEST −0.093R n 132); `bb_width` squeeze → HELPS-BUT-NEGATIVE (TRAIN +0.008R, TEST −0.063R n 178); `ad_slope` and `obv_slope` → NO (TRAIN picked "not confirming"; on TEST "confirming" was the better bucket — sign flips). Baseline TEST −0.116R.

**Part B (2 judged stand-alone 4h rules, stop 1.5 ATR, harness trade model):** `bb_fade` (close outside the band → fade it, T2 1.5R) ALL n 1,078 51.5% / −0.123R, TEST 49.5% / −0.159R → NO (random reference TEST −0.054R); `bb_squeeze_break` (bottom-20% width, then close outside → follow, T2 2R) ALL n 554 56.1% / −0.022R, TEST 55.5% / −0.032R → NO (random reference TEST +0.014R). Context only: squeeze-break TEST longs 63.0% / +0.091R (n 127), shorts −0.153R.

8 judged trials, nothing varied after the run.

### 2026-10-20 (2) — Top-down entry study (4h + 1h direction, 15m trigger) → no live change

**Why (user):** revisiting the flow — "get the 4h timeframe, the 1h timeframe, and then put the trade in on the 15m, so we have more view on where this is going." A quick in-sample look first (no split): trades with both 4h and 1h trends agreeing were 57.2% / −0.046R vs 53.4% / −0.100R with neither. User: "run it."

**Study:** `mtf_entry_study.py`, bar `logs/backtest_reports/prereg_mtf_entry_20261020.md` (written before the code), report `logs/backtest_reports/mtf_entry_20261020.md`. Offline on the 2026-09-23 unified trades + the harness 15m cache; every variant through `unified_backtest.sim_trade_limit` (one trade model). V1 reproduced the recorded harness results exactly. Judged: **V2** (h4_trend and h1_trend both on the trade's side) TRAIN 59.5% / −0.007R (n 294), TEST 53.2% / −0.111R (n 173) → **BETTER-BUT-NEGATIVE** (beats V1 on both halves, TEST ≤ 0); **V3** (V2 + wait ≤ 16 15m bars for a close beyond the prior 4 bars' extreme, invalidated if the original stop trades first, limit at the next open, stop = 8-bar 15m swing capped at the original stop and floored at 0.25 × signal ATR) TRAIN 52.2% / −0.196R (n 207), TEST 62.8% / −0.011R (n 113) → **NO** (worse than V1 on TRAIN). Trigger outcomes on the 467 agreeing signals: filled 320, invalidated 69, no trigger 65, unfilled 13. Diagnostics: V3b (trigger, no agreement) TRAIN −0.126R / TEST −0.084R; control on TEST: trigger +0.036R for our signals vs −0.079R for random entries, but on TRAIN it hurt our signals too (−0.074R) — no consistent information. Random entries at the next open: 55.8% / −0.047R overall vs our signals 55.5% / −0.080R.

### 2026-10-20 — Daily long/short book (pre-registered) → NO; carry line in the Monday review

**Why (user):** after the edge research, "I think we can do both — the daily long/short book and the weekly carry yield line in the review."

**Correction first.** Before writing the bar, the two papers behind the daily book were re-checked (full texts paywalled; abstracts + working-paper abstract): Guo, Sang, Tu & Wang (2024, *JEDC*) find cross-coin lead-lag in **minute** data lasting about ten minutes — not at a daily horizon as the 2026-10-19 note said; Chi, Hao, Hu & Ran (2023, *JFM*) report basis as the strongest daily cross-sectional signal (2017–21), definition and sign unverified. Both priors were written down as low / near zero in the pre-registration, which also notes that our 2026-10-04 carry basket is close to S1's long leg and lost.

**Study:** `xs_daily_backtest.py`, bar `logs/backtest_reports/prereg_xs_daily_20261020.md`, report `logs/backtest_reports/xs_daily_20261020.md`. Cached daily panel (no download): 501 crypto-only perps (Bybit `symbolType` + pegged supplement excluded), 2025-04-12 → 2026-10-03, 509 daily rebalances; decile legs, 0.5 × min(1/nd, 10%) per name, dollar-neutral; cost 0.085% per unit turnover; actual funding (flat 0.01%/8h fallback). Judged: S1 `basis_24h` Sharpe 0.07 / H1 0.49 / H2 −0.29 / MDD 37.6% / 44% weeks green / gross −82%/yr / funding received +183%/yr / long leg −241% cum → **NO**; S2 `btc_catchup` Sharpe −0.87 / −0.90 / −0.86 / MDD 76.7% / turnover 1.23 per day / cost 38%/yr → **NO**. Baseline (random ranking, 20 seeds) mean −1.33, p95 0.17. Context only: S1 at maker cost Sharpe 0.35. Two judged trials; nothing varied after the run.

**Carry line:** `carry_monitor.py` (`fetch` via `BybitFetcher._api` — funding history, instruments, tickers; `format_lines` pure) → `weekly_review.build(..., carry=)` adds a "Carry — cash-and-carry yield on Bybit (description only, not a trade)" section between the cut verdicts and the pick list, also in the Telegram text; a failed fetch prints "Data unavailable this week" and the review still saves. Quarterly = the coin's nearest USDT future expiring in Mar/Jun/Sep/Dec with ≥ 30 days left; basis APR = (mark/index − 1) × 365/days. Round trip 0.31% (spot 0.10% + perp 0.055% taker, both ways). Test `test_carry_line` (APR maths, quarterly choice skipping monthlies and < 30 days, block placement, Telegram, unavailable + negative-funding wording).

### 2026-10-19 (4) — Daily book replayed on 6 months of history (−0.087R); win-rate geometry measured; edge-source research

**Why (user):** "why do we need to wait for this? you could just take past data and simulate our logic" — then "focus on ~80% win rate with 1R only so we can be more consistent; why can't our system do this; are we missing data or looking from the wrong perspective?"

**Replay (`daily_book_replay.py`):** imports `main.select_daily_picks` itself (no re-implementation), feeds it the 2026-09-23 unified backtest trades of the six live rule/TFs in close-time order (`range_reversion_short` = watch source, the rest shadow; 48h `(symbol, direction, source)` dedup; one per symbol per run). Live policy: 526 picks over 179 days, 54.9% / −0.087R / −45.5R; TRAIN (< 07-20) 52.4% / −0.129R, TEST 59.2% / −0.016R; by month Apr −0.189, May −0.123, Jun −0.092, Jul −0.111, Aug +0.048, Sep −0.093. Variants: 1h signals only at 4h closes 55.9% / −0.076R; shorts only 56.2% / −0.058R; 1 pick/day 50.3% / −0.180R. Per rule inside the book: `range_reversion_short` 93.3% / +0.522R (n = 15), `range_reversion_long` +0.097 (n = 11), all four others negative. Caveats: fixed 29-symbol universe (live is a daily top-30); the priority order came from the same backtest's TEST table (flatters, doesn't hurt).

**Geometry (`win_rate_geometry.py`):** plain bracket, whole position, 1R stop, target k ∈ {0.25 … 2}R, 2-day expiry, maker entry/target, taker + slippage on stop/expiry, funding; 15m cache 03-27 → 09-23. Median stop distance 2.32% → stop-out costs ≈ 0.046R.

| target | no-edge theory | signals hit / net | random twins hit / net |
|---|---|---|---|
| 0.25R | 80.0% | 77.4% / −0.059 | 78.3% / −0.036 |
| 0.5R | 66.7% | 65.1% / −0.051 | 64.7% / −0.046 |
| 1.0R | 50.0% | 48.7% / −0.086 | 49.2% / −0.066 |
| 2.0R | 33.3% | 37.1% / −0.108 | 39.2% / −0.065 |

Reading: hit rate is a dial set by the target/stop ratio; our entries add nothing over random at any setting; an 80% hit rate at 1:1 would be a +0.6R gross edge per trade. Nothing changes live. Research write-up: `research/edge_sources_20261019.md`.

### 2026-10-19 (3) — Realignment: daily trader book, BTC-first context with liquidations, Monday weekly review

**Why (user):** "April 12? … we need to realign — I expect us to grow and review our trades every week, not in 3 or 6 months. Imagine yourself as a trader for a living: you trade every day, once on a bad day, 2–3 on good ones; you look at BTC, volume, candles, and the liquidation status." Measured before building: the engine already finds ~6 gated candidates/day; taking up to 3/day on live v2 data (09-23 → 10-17) with hindsight of the whole day = 67.3% / +0.137R, but **first come first served (what live can do) = 61.2% / −0.018R** — shorts 66.7% / +0.154R (n = 30), longs 52.6% / −0.290R (n = 19). A "longs only when BTC trends up" filter was checked on the 6-month backtest and does not help (longs −0.107R with BTC 4h bullish vs −0.118R bearish). **User decisions (asked):** paper for 2 weeks then decide; both directions with the weekly review judging each side; restart the liquidation feed.

**Shipped:** `config.DAILY_*` + `main._daily_priority` / `_daily_picks_today` / `select_daily_picks` (up to 3/UTC day, one per coin, flags `daily_pick` + `daily_pick_seq`, source unchanged; `weekly_eval` copies the flag onto eval rows); `market_context.py` (BTC price/24h, daily+4h trend, RSI/ADX, yesterday's volume vs 20-day average, funding, OI 24h change, yesterday's H/L + 20-day range, breadth/regime, liquidations 24h/4h with coverage; `bybit_data` indicators gained `last_high`/`last_low`); `liq_summary.py` (raw prints → committed `logs/market/liq_hourly.json`, per keeper run, 48h kept, verdict suppressed below 12/24 h coverage); `scan_keeper.yml` runs the collector in the background and folds it before every scan + at hand-over, and runs `weekly_review.py` on Mondays; the brief's new layout (`format_mechanical_brief(daily=…, earlier=…, context=…)` — legacy layout unchanged when `daily` is None); morning brief once a day after the 00:00 UTC close; Engine View off. Tests: `test_daily_book.py` (5), `test_surfacing.py` adjusted (Engine View test turns the view on itself). Dry run on live data in a scratch copy: collector → summary → full scan → brief rendered correctly; weekly review renders with zero picks.

**Liquidation side corrected.** Checked on the merged store: in BTC hours that fell > 1%, 96% of liquidated notional had `side="Buy"`; in hours that rose > 1%, 99% was "Sell" → "Buy" = a LONG was liquidated (Bybit position side). `liq_fade_backtest.py` (research item 1) and `liq_cluster_backtest.py` (fork A) assumed the opposite. The fade study simulated both directions, so its "no edge" mostly stands (its stop anchor used the wrong extreme); fork A's direction-matched cut paired trades with the wrong clusters → backlog.

### 2026-10-19 (2) — Single-coin trend-following study → CANDIDATE (weak), not taken forward

User: "it's too long to wait for 12-31 … there are always opportunities, maybe we're missing something." Answer measured, not argued: the engine already finds ~6 candidates/day (shadow lane 175 in 4 weeks; 53.7% / −0.068R taken all together) — the shortage is trades that pay after fees. The one shape never tested was the opposite of every rule so far (breakout entry, trailing stop, no fixed target, hold for weeks), which the 70% win-rate goal excludes by construction; **the user agreed to judge this study on profit**. Pre-registered (`prereg_trend_study_20261019.md`), built `trend_study.py` (daily breakout N = 20 / 55, 3 × ATR chandelier trail checked on 4h bars, 60-day max hold, taker fees, actual funding; random-entry baseline with the same exit; synthetic sanity check before the run). `derivs_data.fetch_funding` gained `max_pages` and the same never-cache-a-failed-fetch fix as the kline fetcher. Result in the roadmap banner: CANDIDATE for both lookbacks, but random entries match the breakout, so the profit is market direction rather than an entry edge — not taken to a paper test. Also recorded in the backlog: the `failed_breakout_short` replication (R-2026-10-16-1) was run on the post-2026-09-23 backtest window: 51.1% / −0.067R (n = 45) → not replicated.

### 2026-10-19 — Scalp / hold-time study (15m 1:1 scalp → FAIL; 12h cap + news blackout → no effect); harness cache fix

**Question (user):** would 1:1 / 1:1.5 targets on 15m beat today's 4h trade, given news risk on long holds? Before the run: cost math from the cache (median ATR 0.53% on 15m vs 2.38% on 4h → a losing 15m trade pays ≈0.13R in fees vs ≈0.03R; break-even at 1:1 = 54% vs 51%) and today's hold profile (median 7.75h, p75 24h, p90 48h). **Pre-registered** in `logs/backtest_reports/prereg_scalp_study_20261019.md` (bars, variants, calendar, fence around FT#1), then built `scalp_study.py`: reuses `unified_backtest` loading + `sim_trade_limit` (gained an optional `max_candles` hold cap; default unchanged) + `signal_rules.detect_at` with the 15m timeframe enabled in-process only. News calendar from the BLS CPI / Employment Situation schedules and the Fed FOMC calendar (12:30 / 18:00 UTC). **Results in the roadmap banner: A FAIL (below the no-skill baseline), B1 and B2 NO EFFECT.** Interpretation: a short hold does not dodge news risk (the news-window trades did no worse), and shrinking the target trades payoff for hit rate without creating edge — the same lesson as the 2026-09-23 management sweep, now on 15m.

**Harness fix found on the way.** The first run lost ADA/XRP/SOL/ETH and truncated BTC's 15m series (115 of 180 days): VPN timeouts mid-download, and `fetch_closed_klines` cached whatever it had, so the empty files were read back as "no history". Now a failed page returns the partial series for that run and is never cached (`unified_backtest.py`). The 16 broken files were deleted and the study re-run on all 30 symbols; the 26-symbol first run is kept as `scalp_study_20261019_run1_26sym.md` (same verdicts). Trades file slimmed to 4.5 MB (was 68 MB) because `logs/` is committed by the scans.

### 2026-10-16 (2) — Alignment audit applied; CVD on-venue test run → FAIL → fork #4 CLOSED; housekeeping

**Alignment audit (user: "is everything still aligned and relevant?").** Top layer (banners, CLAUDE.md updates, workflows/crons, config flags, scan keeper 25/25, `run_scan.sh` git hygiene, `_check_validated_signals` → `signal_rules`) was accurate. Stale: the 2026-09-10 narrative's metric (+0.05R net) and schedule, levers #2/#3, Phase 5, the backlog (done/superseded items, a 2026→2027 typo on the paper-test decision date), Claude-era medium-term items, the Phase-B preconditions ("Sonnet vs Haiku"), the pre-v13 settings/architecture/cost tables, the glossary's WATCH-tier entry. **Applied:** alignment note + metric sentence in the narrative; snapshot sections relabelled historical; Backlog + Phase Status rewritten (open items only, closed list explicit); CLAUDE.md Phase-B preconditions, data-flow step 6, WATCH glossary superseded note, undocumented test files added. **Housekeeping:** `quarterly-scan` alias removed (it called the Claude API), unused `BYBIT_API_KEY`/`BYBIT_API_SECRET` repo secrets deleted, unloaded `com.user.liqcollector.plist` removed.

**CVD on-venue test (fork #4 Phase 2) — the time-sensitive item.** The collector had run since 08-17 but no loader existed and the first CI artifacts expire 2026-11-15. (1) All 197 `cvd-*` artifacts downloaded (`gh api .../artifacts/<id>/zip`, 22 MB) and merged into `logs/cvd/ci/cvd_YYYY-MM.jsonl` (738,278 unique minute buckets, 19 symbols, 60.0 days, 67% hour coverage). (2) Bar PRE-REGISTERED in the roadmap banner before any run. (3) Built `cvd_data.py` (store → per-bar taker delta with coverage gating → `cvd_slope` exactly as `cvd_backtest.add_deep_flow`, on valid bars only, 6 valid within 12 calendar bars) + `unified_backtest.py --cvd` (feature on every trade, `cvd_confirm_<thr>` filters, section (g) `cvd_study` printing the bar and per-rule verdicts; study files named `unified_<date>_cvd.*` so the monthly fade check ignores them; `rsi_rejection_short` re-enabled in-process for the study only) + `test_cvd_data.py` (5). (4) **First run could not run:** zero 4h trades with a valid slope. Measured cause: inside covered hours the collector captured a median 45/60 minutes (660 dropouts of 6–60 min, under the 10-min stall watchdog), so the 80% coverage gate left 12% of 4h bars valid and no 6-in-12 run. **Amended before reading any bucket outcome** (recorded in the banner): coverage floor 50% + delta scaled by 1/coverage; verdict label NOT_RUN added for the all-skipped case (a missing measurement is never a FAIL). (5) **Re-run: FAIL** — numbers in the banner. Collector cron removed from `cvd_collector.yml` (dispatch kept), dropped from `collector_health.yml`; store kept. Phase 5 (ML meta-filter) closed with it: all three planned predictive inputs (liq clusters, level map, CVD) are now closed or "feature not fix".

**What this leaves.** Two forward tests (per-trade #1 likely expiring 12-31; product #2 at 1/26), the monthly review, the recorded replication of `failed_breakout_short`, and the shadow lane's forward data. No open research fork needs a collector; CI now runs only the scan keeper, the pulse, the paper test and the health check.

### 2026-10-16 — Engine View in the brief; monthly strategy review (Python facts + report-only Codex pass); `backtest` alias fixed

**Context.** The user asked how `eval-scan` works, then why the Telegram brief is nearly always "stand aside", and whether the strategy should be re-assessed monthly ("the market is dynamic") with an AI reading the results — reusing ideas from AutoHedge and Vibe-Trading. Both repos were read: AutoHedge is an LLM "Director" whose free-text output decides trades with no validation or feedback loop (an anti-pattern for this project; only its fixed per-role output contracts are worth keeping); Vibe-Trading's reusable ideas are propose-then-confirm (the agent never touches the store), a changed strategy as a new artifact with no inherited track record, a grounding gate (every figure must match tool output) and freshness labels. The user chose the Codex CLI on his subscription (`gpt-6.1-sol`, medium effort) over a Claude API call.

**Measured first (zero tokens).**
- Since the surfacing gate (09-23): 154 briefs, **149 empty**, 5 real suggestions (CASHCAT, ADA, ENA, US gap-skipped, CHIP) — ≈6–7 surfaced/month. The engine built **169 shadow setups** in the same 23 days; 121 scored.
- Every one of the 179 backtest days had ≥1 candidate across 30 symbols. "Post the best one each day" (priority chosen on TRAIN only): TRAIN 64% / +0.07R → **TEST 54.5% / −0.112R**; monthly Apr 70% → Jun 67% → Aug 65% → **Sep 35%**. Shorts-only 58% / −0.04R TEST. Live shadow lane one-per-day: 68.8% / +0.001R (n=16). The management sweep's "little win" variant (T1 0.5–0.75R) lifts hit rate to 60–70% on TRAIN and stays net ≤ 0 on TEST on every rule. **A forced daily recommendation is breakeven: lots of small green rows, no money.** The bar did not move.
- Binomial check behind the band design: a true-65% rule shows a sub-60% window ~22–28% of the time even at n=30; a true-50% rule hides above 60% half the time at n=3–5. One bad month cannot separate unlucky from broken → judge on the last 30 trades, act only on RED.

**Shipped.**
1. **Engine View** — `config.ENGINE_VIEW_ENABLED/MAX/LOOKBACK_MIN`; `main._engine_view()` merges this run's shadow rows with shadow rows persisted by (quiet) runs in the last 150 min (the keeper run at close+2 min is quiet, so its rows would never be seen otherwise), keeps the earliest copy, ranks by backtest TEST hit rate; `delivery.telegram_bot._format_engine_view()` renders them under "🔬 Engine View (below bar — NOT a recommendation, not counted)" with entry/stop/T1/T2, backtest TEST hit rate + n, and the rule's live shadow record. `weekly_eval.write_lane_stats()` → `logs/performance/lane_stats.json` (per-signal all / last-30 / 30-day, v2 era, all lanes). Nothing counted changes; quiet runs stay quiet. Tests in `test_surfacing.py` (now 6).
2. **Monthly review** — `monthly_review.py` (+ `prompts/monthly_review.md`, `test_monthly_review.py`, 8 tests). `weekly_eval.run_evaluation()` ends with `write_lane_stats` + `monthly_review.maybe_write_facts` (both guarded). Facts = forward test #1 judged by the pre-registered rule (BUILDING / KILL <60% after 20 / PROMOTE / EXTEND / RETIRE / EXPIRED, with pace + projected n at expiry), the **hit-rate band** (GREEN/OK/YELLOW/RED on the last 30 surfaced trades; `band_history.jsonl`), paper test #2 via `xs_momentum_paper.apply_bar` on the frozen `rules_hash`, the shadow lane per rule × direction × month with the surface-bar status, the **daily-pick study** (forward, fixed priority: rules with ≥30 test trades first), the **fade check** (frozen rule by month in the latest `unified_*_trades.json`, freshness fresh/aging/STALE), scan coverage from the keeper ledger, open recommendations, previous review. `ai` = `codex exec -m gpt-6.1-sol -c model_reasoning_effort="medium" -s read-only -C <repo> -o review_<date>.md -` with the instructions + facts on stdin; then `check_figures()` lists every number in the review absent from the facts (dates, times, ids, versions, the JSON block and single digits exempt) and `ingest()` records the JSON block (`recommendations.jsonl`: id, claim, test, would_be_wrong_if, lane, status open → graded by later reviews). One Telegram line. Codex missing/failing → the facts stand alone. CI writes facts (daily eval); only the Mac runs Codex.
3. `~/.zshrc`: `eval-scan` runs `python monthly_review.py ai || true` before the commit; **`backtest` → `unified_backtest.py --max-symbols 30 --days 180`** (was the legacy `historical_backtester.py --full`).
4. CLAUDE.md: UPDATE paragraph, CORE PRINCIPLE amendment (one permitted hosted-model role, report-only), architecture, How-to-Run, shortcuts, workflow, glossary (Engine View, monthly review, band, fade check, daily-pick study).

**First facts file (2026-10-16).** Forward test #1 BUILDING 3/30 (66.7% / +0.105R; pace 1.91/week → projected n ≈ 24 at expiry). Band BUILDING. Paper k56/k91 BUILDING 1/26. Shadow lane n=124: shorts 62.7% / +0.155R vs longs 49.2% / −0.206R; `failed_breakout_short` 71.0% / +0.293R on n=31 live vs 54.5% backtest TEST (one cell of many — the multiple-testing caveat applies). Daily-pick forward: best-rule 75.0% / +0.209R on 16 days (vs 54.5% TEST) — too thin, watch it. **Fade check: Sep 50.0% / −0.327R (n=8) vs prior months 84.0% / +0.431R (n=50) → fading = True.** Coverage 25/25 closes since the keeper started.

**Design decisions recorded.** Judge the band on 30 trades, not a month; RED only on two consecutive sub-60% reviews or ≤12/30; "act" never means re-tuning the losing rule. Recommendations are recorded even when the AI might be right — they enter the pipeline only through `unified_backtest.py` + a new forward clock. The frozen rule cannot be touched by the review (its pre-registration already contains the <60%-after-20 and expiry stops).

### 2026-10-12 — Check-in: nothing decidable yet; scan moved off the Mac (scan keeper)
- **Forward test #1: still n = 2/30.** Two more fires since 10-08: USUSDT 10-09 was `gap_skipped` (the first 15m open after the scan was already beyond T1, so no trade and not counted) and CHIPUSDT 10-10 20:10 is waiting for its 2-day window to end. At ~2 surfaced trades/week, n = 30 lands after the 2026-12-31 hard expiry.
- **Shadow lane:** `failed_breakout_short` went 11/16 independent bets green (+0.38R/bet), all from one week (10-04 → 10-10). Its 95% CI is ~44–86%, and shorts beat longs that week across the board (67% vs 51% green), so this is not separable from its 54.5% backtest yet. It stays in shadow with no action.
- **Paper test #2: the first Monday crons were never created by GitHub** (00:20 and 00:50 UTC both skipped). The hand-dispatched run then timed out at 25 min inside `rebalance`: a real CI rebalance had never run before (the 10-05 weights were built on the Mac, so that CI run was a no-op), and ~520 sequential kline calls through the tunnel don't fit. This week's weights were built on the Mac (96 s, 0 failures) and **week 1 scored: k56 net +3.17%, k91 net +0.72%** (1/26, means nothing yet). Fix: klines fetched with 4 threads like funding (identical weights verified: 21 s), panel columns sorted so fetch order can't matter, `python -u`, timeout 60 min. `rules_hash` unchanged (fetch code is not a rule). `xs_momentum_paper.yml` now has 7 shots (Mon 00:20/00:50/03:23/07:23/13:23/19:23, Tue 06:23), a concurrency group (overlapping shots must not double-append a week) and `ref: master` on checkout (a queued shot sees the earlier shot's output).
- **New `scan_keeper.yml` (the Mac is no longer needed).** A job lives ~5.5h, sleeps until each 4h close, scans at +2 min with retries at +15/+30/+50, and records each close in `logs/scan_keeper/coverage.jsonl`. It chains by dispatching its successor at start (dispatch is not dropped the way schedule is), and an hourly watchdog restarts the chain only if no keeper run is active. After the 00:00 UTC close it also runs `weekly_eval.py` (daily auto-score) and on Mondays it dispatches the paper test. `collector_health.yml` now alerts on any 4h close in the last 24h without an ok ledger line. The Mac launchd scan and `momentum_pulse.yml`'s scan-only retries stay on as redundant backups for now; duplicates are handled by the cross-run dedup and the scorer's signal-bar identity.

### 2026-10-08 — Eval readout corrected (verdict gate + duplicate trades); fork A re-run FAILED → fork C
- **The "it's getting better" eval was a readout artifact.** `head_to_head.md` had flipped to "an edge SURVIVES costs — tradeable-grade" because the shadow lane went −0.167R → +0.006R (n 9 → 32). Five of those were `liquidity_sweep_long` firing on ONE bar (10-05 17:20 UTC: BTC/ETH/SOL/ONDO/USELESS, all green; without them the signal is 46% / −0.31R). Counted as one bet per (4h block, direction), the shadow lane is 21 bets, 43% profitable, −0.17R. The verdict fired on any lane with net > 0, with no n or CI check, and included shadow (rules that failed the surface bar).
- **Fix 1 — VERDICT gate (`weekly_eval.generate_head_to_head`):** judged only on the v2-era SURFACED book (mechanical + watch). It needs n ≥ `HIT_RATE_MIN_TRADES` and a 95% CI of net R per independent bet above zero (`_independent_bets`: same 4h block + direction = one bet; `_mean_ci`). Today it reads "NOT DECIDABLE YET (2/30 trades)".
- **Fix 2 — trade identity = signal bar:** `main.py`'s cross-run dedup only sees setup files on disk, and the Mac's `git pull` fails on DNS at wake, so it re-scanned closes CI had already scanned. `weekly_eval.py` now keys a trade on (symbol, direction, source, signal, signal bar), keeps the first run, marks later copies `status="duplicate"` (never scored or counted), re-marks already-scored copies, and rebuilds `lifetime_stats.json` from scratch when it does. **5 duplicates found:** SUI mechanical 07-27, PEPE watch 08-20, ADA watch 09-17, MUBARAK + PUMPFUN shadow 10-04. The mechanical book goes 55 → 54. The rebuild also completed `by_source/claude` and the discretionary counters (they had only counted part of history). Tests: `test_eval_readout.py` (5). Commits `dd5f3f4`, `5c72b52`.
- **Forward test #1:** n = 2/30 (ADA +0.20R, ENA +1.13R, both 10-05, both confluence 1 — the old EXECUTE gates would have dropped both, which confirms the 10-04 parity fix). This says nothing about edge yet; the "5/week" velocity line is extrapolated from 2 trades.
- **Coverage:** CI alone caught 6/18 4h closes from 10-05 to 10-08. GitHub created no runs at all for hours at a time (e.g. 10-05 06:51 → 14:24), so this is the scheduler, not the VPN. The Mac launchd scan covered nearly every close, which means the forward test depends on the Mac being awake with VPN up.
- **Fork A re-run → FAIL → fork C** (full numbers in roadmap item #3). Liquidation-cluster distance is closed as a promotion candidate. The collected data stays in `logs/liquidations/ci/` (gitignored).
- **Expectancy pinned to the managed trade (user-approved, same day):** every expectancy/PF in `weekly_eval.py` now uses `_managed_rr` (= `net_blended_rr`, the `trade_sim.summarize` definition), so the hit rate and the net>0 guard judge the same trade the harness validated. The pre-registration gained a dated clarification (thresholds unchanged). Stricter on every forward lane (forward test +0.737 → +0.665R).
- **Liquidation collector STOPPED (user-approved, same day):** cron removed from `liquidation_collector.yml` (manual dispatch kept), the in-flight run cancelled, `com.user.liqcollector` unloaded with `-w`, and the workflow dropped from `collector_health.yml`. This frees the shared VPN tunnel for the scan. The CVD collector keeps running (that fork is still open).
- **Still open:** the console "✅ WATCH PROMOTABLE" line pools watch + shadow across all eras.

### 2026-10-04 — Forward-test check-in: n = 0 explained + repaired; regime label NOT informative; cross-sectional momentum = CANDIDATE with a funding caveat
- **State after 11 days of v13.0:** 0 v2-scored trades of the pre-registered rule, 0 EXECUTE/WATCH surfaced, 7 shadow trades (57 % / −0.06R — noise). Every brief said "0 setups".
- **Why n = 0 (offline re-detection, frozen rule, top-45 universe):** 4 gated fires, all 2026-10-02. SANDUSDT (12:00 UTC) was scanned in time and **dropped by the confluence floor** (`tf_confluence 1 < 3`) because `WATCH_REQUIRES_GATES` applied the EXECUTE gates to WATCH; AXS/ATH were outside the live universe (OI < $50M); LTC's 16:00 close had no successful scan in the window. `unified_backtest.py` never gated on confluence (`confluence3` is a filter-study feature only; ~75 % of the rule's validated trades sat in the 0–1 bucket) → the live WATCH population was not the validated one — the same defect class as the 2026-09-23 audit.
- **Fix (user-approved):** `config.WATCH_GATE_PARITY="harness"`; `main.setup_violations(structural_only=)` + `enforce_setups(harness_parity=)` — WATCH gets the harness gates only (rule gates, T1/T2 structure, valid fields, one per symbol, cross-run dedup); EXECUTE unchanged. `test_surfacing.py` gained a regression test replaying the SAND case (kept on WATCH, dropped on EXECUTE, 4/4 and caps behave, structural floor still applies). Pre-registration banner amended with a hard expiry (n = 30 by 2026-12-31 / < 60 % after n = 20 → family closed).
- **CI:** 126 runs / 43 failures (34 %), all Bybit ConnectTimeout through the tunnel; 24/65 4h closes (37 %) scanned inside the 90-min window (00:00 UTC 2/11, 08:00 UTC 1/10). Added retry crons at +20/+50 min (5 shots per close); `collector_health.yml` alerts the scan workflow below 75 % (it never fired at 34 % failure). Local launchd backup: 57 starts / 38 done / 19 DNS aborts (Mac VPN down). **WG_CONF rotated 2026-10-05:** provider identified from old CI logs as ProtonVPN (free plan; interface `10.2.0.2`, Proton IPv6 prefix). A US free server was tried first and failed the health gate 5/5 (Bybit rejects US IPs — confirmed empirically); a Japan free server passed (healthy on attempt 2, scan 3 min, 30/30 symbols). Free-tier servers are shared, so if the timeout rate creeps back the durable fix is a paid server.
- **Measurement 1 — `regime_scorecard.py` (pre-registered bar in the report header):** 606 regime observations (2026-05-24 → 09-26) vs 7-day forward cross-sectional median return / breadth. **NOT INFORMATIVE**: risk_on − risk_off gap −0.27 pp, 90 % block-bootstrap CI [−3.17, +1.65], sign flips between halves (+1.19 / −2.88); does not beat its own input (sign of 24h median change). Label flips on 39 % of pulses. Unregistered leads only: avg_funding_pct ρ −0.18, large_decline_count ρ +0.17 (124 comparisons). → `logs/backtest_reports/regime_scorecard_20261004.md`.
- **Measurement 2 — `xs_momentum_backtest.py` (pre-registered bar in header):** 679 perps, 62 weekly rebalances 2025-07-20 → 2026-09-20, decile L/S, fees + slippage + ACTUAL funding. **CANDIDATE** (k = 56/91 net Sharpe 2.3 / 2.25, ≥ 60 % weeks positive, both halves; FAIL the 25 % max-DD cap at 30 % / 43 %). **Caveats that are the result:** net ≫ gross because the LONG leg *receives* ~1.9 %/week funding from squeezed shorts on hourly-funded new listings (top 10 symbol-weeks = 36 % of it; DEXE one week = 98 %); ex-funding k = 91 Sharpe 1.37, k = 56 1.05; the ≥ 365-day-listed universe is **NO** (no lookback ≥ 0.5 on both halves); k = 28 deciles not monotonic; survivorship inflates the short leg; 48 variants × 3 funding treatments tried. → `logs/backtest_reports/xs_momentum_20261004.md`.
- **Read:** the momentum result is mostly a funding-carry/new-listing effect plus survivorship, not clean price momentum. Next step if pursued: re-run on a point-in-time universe (listing dates from instruments-info `launchTime`), cap per-name weight, and test the funding-carry component as its own, explicitly named product.
- **Measurement 2b — `xs_momentum_v2.py` (same day, bars pre-registered in the header):** point-in-time universe via `launchTime` (listed ≥ 30 d → ~7–8 names per decile leg, ~83 eligible/week), 10 %-per-name cap (binds structurally with < 10 names/leg → leg under-invested, residual in cash — which is part of why MDD falls). **Funding carry as its own product = NO**: N = 10 most-negative-funding longs hedged with BTC short → net −53 %/yr, Sharpe −0.64, MDD 78 %; funding received +300 % of equity but alt price −377 % — the squeezed names collapse faster than they pay; H2 Sharpe −2.66. **Momentum ex-carry (carry names excluded), k = 56/91 = SHIP-CANDIDATE on paper**: net Sharpe 2.64 / 2.55, MDD 23.5 % / 23.9 % (vs 25 % cap), 63 % / 68 % weeks positive, both halves > 2; ex-funding Sharpe 2.21 / 2.05 (removing carry names RAISES it — the squeezed longs were price losers). **Caveats that keep it from being proof:** 62 weeks only; ~7 names/leg; survivorship unfixable (delisted coins absent; direction ambiguous, more likely biased up); MDD pass is at the cap and helped by cash drag; 78 variants tried across v1 + v2 (the ex-carry cut was specified before the run but after seeing v1). → `logs/backtest_reports/xs_momentum_v2_20261004.md`. **Status: eligible for a pre-registered forward PAPER test as a separate product (weekly weights logged, scored weekly, own bar).**
- **2026-10-05 — paper test BUILT and pre-registered (banner above).** First weights file showed the k56 short leg was 6/7 tokenized TradFi perps (XAU, XAG, XAUT, NVDA, SOXS, CL) — a cross-asset bet, not crypto momentum. Bybit exposes `symbolType` (stock 199 / ETF 54 / commodity 4 / forex 3 of 782 listed) → crypto-only filter + pegged-token supplement, frozen into the rules. Re-run (`xs_momentum_v2_crypto.py`, § 5 of the v2 report): TradFi were only 0.7–7.5 % of leg-weeks and −3…−5 % of gross P&L (first TradFi perp listed 2026-03-09), so the earlier result did not lean on them; crypto-only is cleaner: k56 Sharpe 2.87 / MDD 15.5 %, k91 2.60 / 21.7 %. `xs_momentum_paper.py` (rebalance / score, idempotent, rules_hash-guarded, 10 unit tests) → v2.1; first weights 2026-10-05: k56 long ENA/STX/NEAR/BTW/USELESS/AKE, short US/ASTER/GRAM/CASHCAT/MAGMA/BTC; k91 long UNI/ZEC/ENA/PUMPFUN/BTW/AKE, short MAGMA/1000BONK/US/GRAM/XLM/ASTER (6/6, 60 % invested per leg). CI: `.github/workflows/xs_momentum_paper.yml` Mondays 00:20/00:50 UTC, commits `logs/xs_momentum/`; `collector_health.yml` watches it.

### 2026-09-23 (late night) — Forward test locked: pre-registration, surfacing fixes, CI cadence bug found + fixed

**Why:** the plan is now "run the forward test on `range_reversion_short`+volume gate and leave it alone", so the chain that produces that sample was checked end to end before the clock starts.
- **Verified OK:** dry scan (real data, Telegram stubbed) runs clean post-v13 and correctly skips stale 4h signals; synthetic evaluator check confirms a filled trade is stamped `eval_engine=v2_market_open` + `profitable`, and an unfilled limit is `not_filled` (not a loss); `weekly_eval.py` end to end clean; existing tests green.
- **Pre-registered the decision rule** (banner at the top of this file): rule frozen; at n=30 → ≥70%+net>0 promote (small size) / 60–70% extend to 50 / <60% retire the 4h mean-reversion family.
- **Surfacing fix #1 — every candidate clearing the bars is surfaced, not just the first** (`main.split_surfaced_shadow`). Two same-run `range_reversion_short` fires used to push the second into the uncounted shadow lane; concentration is already capped by `enforce_setups`. Brief renders N watch candidates (`telegram_bot._format_watch_block`).
- **Surfacing fix #2 — `SURFACE_MIN_TEST_N=30`** (`config`, `mechanical_setups.TEST_N`, stamped as `signal_test_n`): a rule's hit rate must rest on ≥30 TEST trades to be shown. `range_reversion_long` (73% on n=11) therefore stays in shadow instead of diluting the surfaced book. Tests: `test_surfacing.py`.
- **CI cadence BUG (the real bottleneck):** `gh run list` showed the `0 */2` cron actually ran ~6×/day at random offsets (GitHub delays/drops top-of-hour schedules) → roughly HALF of 4h closes were never scanned within `SIGNAL_MAX_AGE_MIN` → half the forward sample silently lost, which would have doubled the months to n=30. **Fix:** main cron moved to `7 */2`; scan-only retries at `37 0,4,8,12,16,20` and `5 1,5,9,13,17,21` (+37/+65 min, inside the window; pulse step skipped on retries; new `SCAN_QUIET_IF_EMPTY=1` env → a retry that surfaces nothing archives nothing and sends nothing). Local launchd moved from 09/17/22 to 5 min after every 4h close (07:05/11:05/15:05/19:05/23:05/03:05 WIB) as a second backup.
- **Eval readout:** `head_to_head.md` v2 section now prints forward-sample velocity (surfaced v2 trades/week → weeks to n=30).
- **Point 2 done — wider-universe test: FAILED the holdout; live universe NOT widened.** `range_reversion_short`+vol gate on 33 symbols never used to find the gate (top-60 by turnover minus the original 29; reports `unified_20260923_rrs_holdout33.md` / `_rrs_all61.md`): holdout all-period n=120 57.5% / −0.02R, TEST (last 40%) n=48 **50% / −0.21R**; crypto-only holdout TEST 45% / −0.28R. Combined 61 symbols: n=216 64.8% / +0.09R, TEST n=87 57.5% / −0.11R. **Month profile is the real story — monotonic decay on BOTH universes:** 61-symbol book Apr 82% / +0.56R → May 69% → Jun 66% → Jul 57% → Aug 65% → **Sep 50% / −0.23R**. The original 29-symbol 75% was carried by April–June; the rule has run ≈50–57% since July everywhere. **Honest prior for the pre-registered forward test is therefore 50–60%, not 75%.** The test still runs exactly as registered (it is cheap and the only clean answer), but the bar is now expected to FAIL; plan the next product accordingly rather than waiting idle. 1h variant not tested (the 4h failed its holdout; no reason to expand).
- **CI robustness (same night):** first dispatched run died on a Bybit `ReadTimeout`; second hit the 20-min job timeout because the VPN route to `api.bybit.com` was dropping kline calls one by one while `api.bytick.com` (used by the pulse) answered. Third run "succeeded" in 18 min with 17/30 symbols missing: `api.bytick.com` answers **403 "ip is from the usa"** on US-located runners, so the failover ping-ponged and the abort was swallowed at the symbol level. **Final design (commit `b5127ed`, 4th dispatched run: 2 min 13 s, 30/30 symbols):** every fetcher call goes through `BybitFetcher._api` — a NETWORK failure flips to the other live host and counts toward a budget of 4 *consecutive* failures (reset on any success); an API REJECTION (`FailedRequestError`, the 403) marks that host dead for the run; `BybitHostsDown` propagates out of the snapshot so `main.py` retries the whole fetch 3× (start host bybit → bytick → bybit). `momentum_pulse.fetch_tickers` tries bytick then bybit for the same 403 reason (it had been silently "aborting pulse" on US runners — exit 0, no hot-list refresh). **The WireGuard endpoint is the real dependency:** if `collector_health.yml` alerts or scans keep timing out, rotate `WG_CONF`.
- **State after tonight / what to do next.** (a) Nothing to do on the forward test but run `eval-scan` weekly and read `head_to_head.md` § "Eval engine v2 era" (velocity line + per-signal promotion status). (b) Check `gh run list --workflow=momentum_pulse.yml --limit 30` in a week: the goal is a run within 90 min after EVERY 4h close; if closes are still missed, add retry crons, do not widen the freshness window. (c) Because the rule's monthly profile decayed to ~50% by September on both universes, expect the pre-registered test to land in the <60% branch; use the waiting time to define the next product's success metric (weekly cross-sectional momentum is the only remaining direction with evidence behind it) rather than another 4h price-pattern idea. (d) Oct 8 liq-cluster re-run and the CVD Bybit-bucket loader stay on the list, but only as *filters tested on this rule in the shadow lane*, never as live changes during the test. (e) Risk engine (Phase B prerequisite, pure Python, wired to nothing) is optional filler work.

### 2026-09-23 (night) — Maker-fee fill model tested → adopted as the trade model (`ENTRY_MODEL="limit_open"`)

**Built.** `trade_sim.simulate_limit` (post-only limit at the next 15m open, improved by `offset×ATR`; fills only if price trades THROUGH it within `wait` bars — a touch is not a fill; simulated from the fill bar with the same engine) + per-leg fee model `cost_rr_legs` ("maker_entry": maker on entry and take-profits, taker+slippage on stops/BE/trail/expiry; the legacy "taker" path is byte-identical). `config.MAKER_FEE_PCT=0.0002`. Harness section (f) compares, per rule, market baseline vs 9 limit variants (offset {0, 0.15, 0.3} × wait {2, 4, 8}), and re-costs the SAME filled subset at taker so fee effect and selection effect are separated. Test added (`test_limit_entry_fill_and_fees`).

**Result (30 symbols, 180 d).** Limit at the open (offset 0) fills 96–99% of signals within 30 min and improves net by +0.03..+0.08R on EVERY rule with hit rate unchanged (pure fee effect): liquidity_sweep_long 1h −0.18 → −0.10; trend_pullback_short −0.07 → −0.03; failed_breakout_short −0.13 → −0.10; rsi_bounce_long −0.17 → −0.16; range_reversion_short +0.26 → **+0.33R at 79% (n=58)**; range_reversion_long −0.05 → +0.02. Offsets (0.15–0.3 ATR) raise hit rate a few points via selection but cut fills to 20–70% — not adopted. It does NOT flip the losing rules; it widens the margin on the one that works.

**Adopted.** `ENTRY_MODEL="limit_open"`, `LIMIT_WAIT_BARS=2`, `LIMIT_OFFSET_ATR=0.0` — used identically by the evaluator (`weekly_eval.evaluate_setup` → `simulate_limit`; unfilled → status `not_filled`, excluded like `not_triggered`; rows carry `entry_model`/`fee_model`/`fill_bar`), the harness default (`sim_trade`; `--entry market|limit_open` override; unfilled counted in the header) and the brief ("Entry: post-only LIMIT at ~price, cancel if not filled within 30 min — do NOT chase"). The 2026-09-23 report was regenerated under the new default.

### 2026-09-23 (later still) — Research item 1 (liquidation forced-flow fade) → NO EDGE on available data; surfacing gate + shadow lane shipped

**Item 1.** `liq_fade_backtest.py`: collector prints (43,765, 19 symbols, 45 days, 45% hourly coverage; bars eligible only when the collector was alive ±1h; side="Sell" = long liquidated → fade LONG), closed-15m signal bars, entry next open, 1-day window, `trade_sim`, 72-combo grid × {fade, continuation} × stop pad × T2. Result: 36 combos with ≥15 trades; median profitable% fade 47.7 / continuation 44.7; **0 combos net-positive on both chrono halves**; max n=57 (54%, test half 39%). The few "good" rows are n≤19. Verdict: no evidence for a liquidation-fade edge, and the sample is too small to prove absence — re-run only after ≥4 months of ≥80%-coverage data (collector health now alerts daily). Report: `logs/backtest_reports/liq_fade_20260923.md`.

**Research program summary (items 1–4, all on the unified engine, all negative):** funding squeeze, OI divergence, session gating, liquidation fade. The only rule that repeatedly survives is `range_reversion_short` + `vol_spike≥1.5` (test 66–78%, n 23–41, CANDIDATE).

**Shipped — surfacing gate + shadow lane.** `config.SURFACE_MIN_HIT_RATE=0.60`: of the gated WATCH candidates, only the first with a unified-backtest TEST hit rate ≥60% is shown in the brief; the rest are persisted as `source="shadow"` / `tier="shadow"` (`main.split_surfaced_shadow`), evaluated by eval-scan like any setup, and excluded from the hit-rate/expectancy book exactly like watch (weekly_eval + backtester treat `("watch","shadow")` together; `by_source["shadow"]` bucket). Net effect for the user: the brief shows range_reversion_short/long only (the ≥60% rules) or nothing; the 50–55% rules keep accumulating forward v2 data silently. Dry-run verified.

**Honest state.** A 70% multi-signal screener is not available from price/positioning/liquidation data at 1h–4h horizons with a 2-day hold at taker cost. Remaining untested levers: maker-fee fill model in `trade_sim` (+~0.03R to every rule), weekly cross-sectional momentum (expectancy route, ~55% hit rate), and re-running item 1 when the liquidation store is 4× deeper.

### 2026-09-23 (later) — Research items 2/3/4 tested on the unified engine: funding squeeze, OI divergence, session gating → NO EDGE

**Built.** `derivs_data.py` (Bybit public funding-rate history + open-interest history, paginated + cached, look-ahead-safe `DerivIndex`, `attach_to_df` adds funding_rate / funding_mean24h / funding_z / oi_chg_24h_pct / price_chg_24h_pct / settlement_close per bar); two candidate rules in `signal_rules.py` — `funding_squeeze_short/long` (crowded funding + OI building + price flat, at settlement; `detect_at(params=...)` hook for sweeps; inert without positioning columns, so live is unaffected); harness: positioning + calendar per-trade features, 7 new filters (funding bucket/side/z, oi_divergence, oi_chg_24h, settlement_bar, session), `funding_sweep` grid (32 combos × 2 rules), `--no-derivs`. Test added.

**Result (30 symbols, 180 d, 1,988 trades, 368 filter cuts).** Pooled across all signals on TEST: fading the funding crowd 54.4% vs with-crowd 49.6% (within noise, both net-negative); funding z-score buckets none positive; OI divergence classes 49–58%, all net-negative; settlement bars 52% vs 53%; session 21–23 UTC (the BTC drift window) was the WORST bucket on test (41%, −0.45R) — the BTC seasonality does not transfer to 2-day alt setups; hour 16–24 UTC weakest. Funding-squeeze sweep: best TRAIN combos 60–68% / net + collapse on TEST to 40–54% / net − for BOTH directions across the whole grid → overfit, not a signal. Verdicts: all NO except `failed_breakout_short` in the 03–04 UTC session (n=21, 62%, one of 368 cuts → noise-level).

**Still standing.** `range_reversion_short` + `vol_spike≥1.5`: this run all-period n=57 80.7% / +0.30R, test n=23 78% / +0.18R, positive net in 5 of 6 months (Sep −0.27R); the earlier single-signal run gave n=101 75% / test n=41 66% / −0.04R (sample changes with dedup competition). Consistently the best rule, still under n=30 on test → CANDIDATE, kept WATCH.

**Conclusion.** Positioning data (funding, OI) and calendar effects do not rescue 1h/4h indicator entries with a 2-day hold. Remaining research item = #1 forced-flow fade on the collector's liquidation data (Aug–Sep window only), then cost reduction (maker fills) — both via the harness. If #1 also fails, the honest end state is a low-frequency range-reversion-short-only stream plus an expectancy-positive weekly system, not a 70% multi-signal screener.

### 2026-09-23 — v13.0: whole-system audit → unified trade model, hit-rate metric, WATCH gated, first unified backtest

**Trigger.** User: last eval-scan was "all stop loss" — is our win rate wrong, where did we go wrong? Unbiased audit (data + two code audits) instead of another tuning pass.

**Audit findings (all verified in code).** (1) `_check_validated_signals` ran on `df.iloc[-1]` = the still-OPEN 4h bar (Bybit's newest row); the backtester only saw closed bars → different signal population. (2) The evaluator's "entry zone" triggered a short on `high >= entry_low` — a market order filled at the candle CLOSE; 97% of setups "triggered" on candle 1 and could be stopped by that candle's pre-fill range. (3) Backtester: 48×4h = 8-day hold, zero costs, static target, signal bar excluded; evaluator: 2-day hold, costs, T1/BE/trail, entry bar included. (4) `build_watch_candidate` took the PRE-gate top setup → 108/133 watch rows were confluence 1–2, net −0.20R, and they were most of what reached Telegram (the "all SL" batch was 17 watch trades, 0 execute). (5) Power: EXECUTE ≈ 0.6 trades/day, sd ≈ 0.9R → the ±0.05R bar needed ~1,500 trades; 30% of rows were same-symbol re-entries within 48h. (6) Monthly re-validation reused ~82% of the same data across ~52k parameter fits keeping max-of-5 OOS → the reject→strong flip-flops were noise. Also: summary.md mixed watch into headline WR while lifetime_stats excluded it; funding always charged as cost; 41 `no_data` rows never retried; one corrupt DOGE setup (stop at 1/10 of entry) was scored.

**User decision.** Metric = hit rate: ≥70% of surfaced suggestions profitable in eval-scan, consistently, before any real trade. Open to new data/perspectives (chart patterns, tradebook). Implemented with a net-expectancy>0 guard so the rate can't be bought with tiny targets.

**Shipped.**
- `trade_sim.py` — single simulator (market at next 15m open; wick stops; stop-before-target tie; T1 50% partial → BE; +0.3R lock after 1R prior-candle MFE; expiry MTM; costs via risk_pct; `profitable`, `net_blended_rr`, `max_adverse_rr`). 9 tests.
- `signal_rules.py` — `compute_indicators` + `detect_at(df, i, tf)`; the 7 rules ported verbatim; `SIGNAL_TIER`/`SIGNAL_TFS`. `bybit_data._check_validated_signals` is now a wrapper on the last CLOSED bar; `_split_closed` drops the open bar (live price kept for entry reference); kline limits 1h/4h 100→300 for warm-up parity. 4 tests.
- `mechanical_setups.py` — freshness gate `SIGNAL_MAX_AGE_MIN` {1h:45, 4h:90} min (CI at even UTC hours catches every 4h close; in-between runs skip 4h as stale — logged); ranking table now = unified-backtest TEST hit rate; confidence from hit rate.
- `main.py` — WATCH lane requires the structural gates (`WATCH_REQUIRES_GATES`); no observation fallback; "never silent" retired — an empty brief is valid. Brief says "Entry: at market now".
- `weekly_eval.py` — scores via `trade_sim` (market-at-open), `gap_skipped`/`invalid_levels` statuses, `no_data` retried for 14 days, `eval_engine="v2_market_open"`, profitable% + Wilson CI in head_to_head (by source / watch promotion / signal), promotion bar = ≥70% & net>0 & n≥30, "Eval engine v2 era" section, summary headline excludes watch, v13.0 version line. Marker v13.0 added (baseline execute book: 353 t, 43.1% profitable, −0.178R net).
- `unified_backtest.py` — closed 4h/1h signals → 15m forward sim through `trade_sim`; live-universe symbols (from logs/setups) + majors; live dedup mimic; per-trade features (BTC alignment, 1h/4h/1D confluence proxy, risk band, hour, weekday, ADX, vol spike, EMA distance); chrono 60/40 + monthly walk-forward; 188-cut filter study; management sweep (T1/stop/T2/trail, hit-rate objective s.t. net>0); SHIP/CANDIDATE/NO table. Reports → `logs/backtest_reports/`.

**First unified backtest (30 symbols, 180 d, 2,167 trades).** Default config TEST profitable% / net: liquidity_sweep_long 1h 51.3% / −0.25; trend_pullback_short 4h 52.6% / −0.18; failed_breakout_short 4h 54.5% / −0.12; rsi_bounce_long 51% / −0.09; rsi_rejection_short 38.8% / −0.23; range_reversion_short 62.5% / −0.07; liquidity_sweep_long 4h 44% / −0.38; range_reversion_long 72.7% / −0.04 (n=11). **Every former EXECUTE signal is net-negative out of sample under the real trade.** Costs remove 0.07–0.17R/trade (worst on 1h tight stops). Management sweep: hit rate can be pushed to ~60–67% but net stays negative — the two objectives diverge. Filter study: one real lead, `range_reversion_short` with `vol_spike≥1.5` (bucket: test 81%/+0.23R n=21). Re-run with the gate inside the rule (what runs live): all-period n=101 75% / +0.19R, test n=41 65.9% / −0.04R → CANDIDATE.
**Live set now:** all 6 remaining rules WATCH (gated), `rsi_rejection_short` + `liquidity_sweep_long` 4h disabled, volume gate on `range_reversion_short` (`RANGE_REVERSION_SHORT_MIN_VOL_SPIKE=1.5`). EXECUTE lane empty by design until a rule clears the forward bar.

**Withdrawn.** "Price-pattern engineering is a dead end" (2026-08-09) — drawn from the broken chain, unestablished either way. Fork A / CVD continue but must be validated on the unified engine before promotion.

**Next.** (1) Let eval-scan accumulate v2-era trades; watch the "Eval engine v2 era" table. (2) New predictive inputs via the harness: liq-cluster distance and CVD slope as per-trade features in `unified_backtest.py` (the loaders exist in `liq_cluster_backtest.py` / `cvd_backtest.py`); funding-rate and OI history (public Bybit endpoints) as features; simple chart-structure features (BOS/CHoCH, distance to prior swing) before any pattern library. (3) Consider maker (limit) entries to cut the fee side, since cost is 0.07–0.17R of the gap — needs a fill model in `trade_sim` first.

### 2026-09-17 — CI collector outage (Sep 15–17) root-caused + fixed: split-tunnel VPN, retry-across-window, health alert

- **Outage found during a "do we have enough data?" check:** the liq collector had **zero clean CI successes since Sep 10** (24 cancelled + 5 failed runs; only 0.1 MB of artifacts in 7 days vs ~1.7 MB the prior month), CVD partially degraded, and even 4 scan runs died — an entire week of fork-A collection mostly lost with no signal to the user. Root cause, two layers: (1) the WireGuard endpoint went flaky ~Sep 15 (tunnel handshakes but Bybit WS gets ping/pong timeouts or can't connect); (2) the tunnel was **full-tunnel (0.0.0.0/0)**, so when the endpoint degraded the RUNNER ITSELF lost contact with GitHub → GitHub killed the job ("The operation was canceled", uniform ~8-min cancels across all three workflows).
- **Fix 1 — split-tunnel VPN** (`.github/actions/bybit-vpn` composite action, shared by all 3 workflows): resolve Bybit's CloudFront IPs on the clean runner network, pin them in `/etc/hosts` (so mid-run socket rebuilds reuse routed IPs), and set `AllowedIPs` to ONLY those /32s. GitHub/pip/Telegram traffic stays direct → a dead VPN endpoint can no longer take down the runner. Telegram from US runners needs no VPN (the ISP block is local-Indonesia only), so alerts survive VPN outages too. Plus a **health gate**: Bybit must answer `GET /v5/market/time` through the tunnel; 5 rebuild attempts, then fail fast with a clear error.
- **Fix 2 — retry across the window** (both collectors): a WS death (`sys.exit(1)`) previously forfeited the whole 6h window after ~2 min. Now the step rebuilds the tunnel and relaunches the collector with the REMAINING second-budget until the 5.5h window is spent — the endpoint flaps, so later attempts recover mid-window. Clean self-exit → success; budget spent without one → failure (honest signal for monitoring).
- **Fix 3 — `collector_health.yml`**: daily 06:45 UTC no-VPN watchdog; reads the last 24h of run conclusions via the GitHub API and Telegram-alerts when any workflow is under 50% success. Tested live: correctly reported liq 0/4 / cvd 0/3 and delivered the alert. The "watchdog for the watchers" the Sep 10 stall-watchdog era was missing.
- **Fork-A schedule impact:** ~7 of the 28 extension days were lost at ~pre-watchdog coverage. If the endpoint itself stays unhealthy even through the split tunnel, the remaining fix is rotating `WG_CONF` to a fresh server config — the health alert now makes that visible within a day instead of a week. Re-check data volume before the ~Oct 8 re-run; extend the window if coverage stayed poor (the extension was granted on data-quality grounds; a collection outage is the same grounds).
- (Same session: the local `venv/` had been deleted — rebuilt with Python 3.14 + `requirements.txt`; all local aliases (`scan`/`pulse`/`eval-scan`/`backtest`/`trade`) share it and were broken.)

### 2026-09-10 (3) — Monthly signal re-validation (first since Jul 29) + live-set changes

- Ran the full `backtest` pipeline on fresh data (15 symbols, 4h + 1h, 18 formulas). **Live set verdicts:** `trend_pullback_short` 4h HOLDS by a thread (top combo +0.037 gross/100% robust, #2-5 marginal/overfit — matches its live 43-trade record of +0.008 gross ≈ −0.05 net); `failed_breakout_short` 4h HOLDS (+0.096/N=63/67%); `liquidity_sweep_long` confirmed BOTH TFs again (1h +0.098/100%). **`rsi_rejection_short` FAILED on 1h** (every top combo test-negative on fresh data) while its 4h variant flipped to ★ STRONG (+0.283/N=82/100%) → **1h detection REMOVED** per the drift rule; only 2 live trades existed, so the cost is ~zero. The 4h variant is a promotion candidate pending a **2nd consecutive monthly pass** (new standing rule for reject→strong flip-flops) and pairs with the CVD slope-confirm fork.
- **Added `range_reversion_short` + `range_reversion_long` as WATCH-tier signals** (4h, validated params: short rsi>70/adx<25/range≥5%/prox 1%/stop high_20+0.7·ATR; long rsi<30/adx<18/range≥4%/prox 1.5%/stop low_20−0.3·ATR; target 1.5R, structural `stop_price`). Both ★ STRONG on Sep 10 (+0.250/N=30 and +0.196/N=23, 100% robust) but previously rejected → 2nd-pass rule applies. The long doubles as long-side coverage (the only EXECUTE long has fired 0 times live in ~7 weeks). `macd_momentum_*` passed again on one TF each but stay out (repeat flip-floppers). 6/16 formulas flipped status in 6 weeks — reinforces the 08-09 "price-pattern layer is regime-noisy" conclusion.
- **Watch-lane attribution fixed** (`weekly_eval.py`): eval results now carry `signal_name` and the promotion readout keys on it — previously all 74 watch trades collapsed into one "(unknown)" row, blinding the per-signal table the readout exists for. Legacy watch evals stay unlabeled; new ones split correctly.
- Verified: sliding-window smoke over 20 symbols → 0 `rsi_rejection_short` fires, both range signals fire at plausible rates with `tier=watch` + structural stops; all 6 `test_signal_levels` drift tests pass.
- **Anchor-demotion guard** (`mechanical_setups._build_one`, found while verifying "can this change worsen the book?"): a WATCH co-fire with higher gross expectancy could hijack a mixed same-direction group's anchor and demote an execute-worthy setup into the watch lane — latent since `rsi_bounce_long`, about to become live-relevant (`range_reversion_long` 0.20 co-fires with `liquidity_sweep_long` 0.04–0.08 at swept range bottoms → would have suppressed the only EXECUTE long). Now EXECUTE signals always outrank WATCH for anchoring; watch anchors only all-watch groups. Verified with a synthetic co-fire test (mixed→execute, watch-only→watch).
- **Expected live impact (audit against this at the next eval-scans):** EXECUTE book composition unchanged except the absence of `rsi_rejection_short` 1h (2 trades in 7 weeks, 1W/1L — counterfactual counted WR 51.1%→51.2%, i.e. nil; the formula is freshly test-negative so future absence is neutral-to-positive); WATCH lane gains two validated-formula candidates that outrank observation fallbacks; **measured win rate / net expectancy cannot regress by construction** (watch is excluded from every counter). This is hygiene + candidate incubation, NOT edge creation — the book stays net-negative until a predictive input lands.
- **Decision recorded:** `trend_pullback_short` 4h (net-negative but ~95% of execute flow) stays live until the ~Oct 8 fork-A checkpoint — the signal set gets restructured there in one pass, informed by the fork-A re-run.

### 2026-09-10 (later) — ZERO-CLAUDE POLICY + audit fixes + doc truth sweep

- **Zero-Claude policy (user decision): the project makes NO Claude API calls anywhere.** `config.DELTA_ANALYSIS_ENABLED=False` retires delta analysis — it was the last live call, and since v12.0 its ACTION rules fed a prompt nothing loads (open-circuit). `quarterly-scan` retired for the same reason. **The learning loop is now fully algorithmic:** eval-scan → `lifetime_stats.json` → `generate_strategic_rules()` (pure Python, anti-overfit gated) + `head_to_head.md` net-of-cost verdict + version segments + WATCH promotion readout; findings enter the live pipeline ONLY via the validated promotion path (monthly `backtest` OOS validation → signals/config). Phase 5 (owned scikit-learn take/skip meta-filter) remains the planned fully-closed ML loop, data-gated. All Claude tooling stays dormant + reversible. Monthly Claude cost: **$0**.
- **Version-segment audit was watch-blind — fixed.** `backtester.py::report_version_segments` now excludes `source="watch"` (watch bypasses gates BY DESIGN). Its "gate NOT enforced" alarm was false: all 56 confluence<3 "violations" were watch-tier; the gated book has 0 (one claude-era 4/4-rank1 remains, n=1 historical). Corrected POST segment: **92 gated forward trades, 43.5% WR (+12.2pp vs PRE 31.3%), −0.065R expectancy, PF 0.85**.
- **v11.3 marker CLOSED** (resolution recorded in `version_markers.json`): WR target VALIDATED (43.5% ≥ 34%), expectancy target NOT met (−0.065R < 0). De-noising worked; profitability needs a predictive input (fork A / CVD / Phase 5), not more gates — consistent with the 2026-08-09 meta-conclusion.
- **CVD collector got the stall-watchdog** (`CVD_STALL_SECONDS`, default 10 min) — same quiet-WS-death fix as the liq collector. Matters before the on-venue confirm: coverage gaps silently corrupt per-bar CVD reconstruction.
- **Doc truth sweep** (CLAUDE.md + progress.md living sections): pulse cadence 4h→2h; scan counts 50→100 / 25→30; main.py no longer described as running a live Claude shadow; Claude-path sections tagged DORMANT; cost section marked $0; stopgap liq daemon note → "kept deliberately as gap-filler"; broken `~/.claude/plans/…` pointer removed; architecture tree/table gained the collectors + fork-A/CVD research scripts; kline-cache "REFRESH before harness runs" gotcha documented.

### 2026-09-10 — Fork A first pass: liq-cluster backtest RUN (inconclusive → one extension) + collector watchdog

- Downloaded all 112 `liquidations-*` CI artifacts + merged with the 2 local daemon files → 22,014 unique events / 31.3 days / 19 symbols → `logs/liquidations/ci/` (gitignored; now the canonical store since artifacts expire after 90 days). Re-download recipe: `gh api "repos/RenaldoLouis/Telegram_crypto/actions/artifacts?per_page=100" --paginate --jq '.artifacts[] | select(.expired==false and (.name|startswith("liquidations"))) | "\(.id) \(.name)"'` → `gh api "repos/.../actions/artifacts/<id>/zip"` per row → unzip each as `<artifact>_<name>.jsonl` into `logs/liquidations/ci/` (the loader dedups).
- Refreshed the 20-symbol kline cache (4h + 1h; the harness reads cache-first and it was stale from Jul 29/Aug 9 — a re-run MUST refresh or it silently tags zero trades). TONUSDT is delisted on Bybit (klines end Jun 15) — self-excludes.
- Ran `liq_cluster_backtest.py` on 4h + 1h, plus new `liq_cluster_deep_dive.py` (per-symbol / per-direction / per-month / coverage-sensitivity / alternate chrono split — keep slices identical for the re-run).
- **RESULT: promotion bar NOT met** (1h NEAR TEST −0.066 < 0 on the harness split) **but** the 0.5–1.5A near-ring beats the book OOS by +0.078R, survives coverage sensitivity, and near-ring LONGS are +0.396R net / 62% WR (n=26) — the first non-dead long lead. Underpowered: collector duty cycle was only 44% (~14 effective days). Full detail + decision in roadmap item #3.
- **Root cause fixed:** pybit WS dies quietly after VPN blips → zombie collectors. Added `LIQ_STALL_SECONDS` watchdog (default 2700s) to `liquidation_collector.py` — rebuilds the socket after 45 min of zero events across 20 perps; restarted the local launchd daemon on the new code (it had been silent 13h with VPN up; progress.md previously said it was stopped, but it had come back at login — kept deliberately now as gap-filler while CI is flaky, dedup handles the overlap). **Re-run scheduled ~2026-10-08; if the bar fails again → fork C, no second extension.**

### 2026-08-26 — v12.0 migration complete: mechanical-primary, Claude off the scan path
- **Flipped `PRIMARY_SOURCE` → `"mechanical"`** (commit `8488cf7`). Mechanical is now the only delivered scan source, everywhere (12 CI + 3 local runs).
- **Claude scan call gated off** — `main.py` wraps the shadow block in `if config.PRIMARY_SOURCE == "claude":`, so `analyzer.analyze()` is never invoked on the scan path (CI *or* local). **Zero scan Claude tokens.** Claude now only spends on `eval-scan` delta analysis.
- **Head-to-head shadow retired** — vestigial; the real bar is +0.05R net-of-cost, not "beat Claude". `generate_head_to_head` still runs but the `claude` lane stops accruing new trades (history kept).
- **Phase-4 flip gate bypassed deliberately** (user decision) — flip was philosophical (own the edge / stop paying for a non-decision-maker), NOT a proof mechanical beats Claude. **Edge remains UNPROVEN** — mechanical still net-negative, still SEARCHING per the north star. Fully reversible via `PRIMARY_SOURCE="claude"`.
- Docs synced: CLAUDE.md § Setup Source + CORE PRINCIPLE + Scheduled Runs, progress.md Current Status/roadmap/checklist.

### 2026-08-20 — WATCH tier ("always an opinion") + ride-the-wave rejection + 2h cadence
- **WATCH tier** — never a silent scan. EXECUTE (validated → gated → counted) vs WATCH (best-available, `source="watch"`, paper-track only, excluded from the edge book). `main.py::build_watch_candidate` + `_observation_candidate`; rendered under "👀 Watch Candidate". New CLAUDE.md operating-discipline rule #6: _empty EXECUTION valid; empty SURFACING is a bug._
- **Learning-loop integrity** — `weekly_eval` keeps WATCH out of every EXECUTE-shaping artifact (`update_lifetime_stats` global counters, `generate_recent_performance`, `_load_recent_eval_details`) while tracking it in `by_source["watch"]` + a visible head_to_head row. Hardened `_group_stats([])` (empty group KeyError'd head_to_head). Verified end-to-end with synthetic evals.
- **`rsi_bounce_long`** — first WATCH-tier signal (oversold bounce, 4h; gross +0.108R/N20 but net-marginal). Oversold → does not chase spikes.
- **Ride-the-wave `momentum_continuation_long`** — built + validated → OVERFIT (train +0.66R → test −0.56R), NOT promoted; documented rejected candidate. Reconfirms: no validated price-pattern long catches a spike on this universe.
- **Cadence 4h→2h** CI (`0 */2` cron; mechanical-only, ~0 extra cost) → doubled coverage + eval velocity.
- **Git hygiene** — `run_scan.sh` + `~/.zshrc` aliases now `git add logs/` not `git add -A` (was sweeping WIP source into "save logs" commits).
- Commits: `2a38673` (core, auto-swept) · `4f202ac` · `fca23cc` · `3485057`.

### 2026-07-22 — Keyless Bybit (removed API key entirely)

**Why:** The Bybit API key expired (ErrCode 33004). Investigation showed the whole system only ever calls **public** Bybit endpoints (`get_tickers`, `get_kline`) — verified live: identical 755 tickers returned WITH the expired key and with NO key. The key authenticated only *private account* endpoints (balance/positions/orders), which this Phase-A analyst system deliberately never touches. Without an IP whitelist Bybit keys auto-expire every 90 days, and a dynamic VPN IP can't be usefully whitelisted (whitelist = fixed IP list) — so going keyless kills the whole recurring problem. `momentum_pulse.py` was already keyless; this makes the rest consistent.

**Changes:**
- Keyless `HTTP(testnet=False)` in `fetchers/bybit_data.py`, `weekly_eval.py::get_bybit_client()`, `historical_backtester.py`.
- Removed `BYBIT_API_KEY`/`BYBIT_API_SECRET` from `config.py` (comment left explaining why — do NOT re-add unless a private/order endpoint is ever added in Phase B), `.env`, and the `.github/workflows/momentum_pulse.yml` env block.
- Docs updated: `CLAUDE.md` (Environment Setup) + `progress.md` (GitHub Actions secrets line).

**Unchanged / notes:**
- **Data accuracy unaffected** — public market data is identical regardless of key.
- **VPN still required** for local runs — Indonesian ISPs block Bybit's servers (network reachability, not auth).
- User-side (optional): delete `BYBIT_API_KEY`/`BYBIT_API_SECRET` from GitHub repo secrets; revoke the old expired key on Bybit.

**Verification:** `config` no longer exposes the key vars; keyless `get_top_movers(5)` + `get_kline` → `retMsg: OK`; grep confirms zero remaining `BYBIT_API_*` references in code/docs.

### 2026-07-21 (v12.0) — Mechanical-Primary / Claude-Shadow Architecture (Phases 0-3)

**Why:** Claude was inventing every price (entry/stop/T1/T2) + ranking/direction — the system's core edge depended on a black box Anthropic can change or deprecate anytime, and a Claude API failure crashed the entire scan. Goal: make a pure-Python mechanical engine the primary source, run Claude in shadow, and prove (with our own eval data) whether mechanical beats Claude on expectancy → path to full independence. See "Current Status & Roadmap" at top for live state and next steps.

**Phase 0 — enforce + prompt cleanup:**
- `analyzer/prompts.py`: removed stale "predicted_rr = 1.5" lines that contradicted the 0.75-1.0R T1 rule.
- `main.py`: split `validate_setups` → `setup_violations()` (per-setup blocking checks) + `enforce_setups()` which now **DROPS** rule-breakers (T1>1.0R, T2<1.5R, long-volume, blacklist, confluence<3, bad enums) and re-ranks — previously violations were only logged.

**Phase 1 — mechanical engine + graceful degradation (shadow: delivery unchanged):**
- `signal_levels.py` (new): shared entry/stop/target math, drift-guarded by `test_signal_levels.py` (6 tests).
- `mechanical_setups.py` (new): `build_mechanical_setups()` turns fired validated signals into full setups (entry/stop/T1/T2 + deterministic rank/confidence/confluence), zero LLM.
- `fetchers/bybit_data.py`: surface `high_20`/`low_20`/`swing_high`/`swing_low` for structural T1.
- `main.py`: `run_screener` rebuilt — mechanical built FIRST, Claude wrapped in try/except → any Claude failure (quota/$cap/timeout/API) degrades to mechanical-only delivery, never crashes. Both sources saved to one setup file tagged `source`.
- `delivery/telegram_bot.py`: `format_mechanical_brief()`. `config.py`: `PRIMARY_SOURCE` (default `"claude"` = shadow) + `MECHANICAL_MODEL_TAG`.

**Phase 2 — head-to-head measurement:**
- `weekly_eval.py`: per-result `source` + `backtested_signal` tags, `by_source`/`by_signal_backed` lifetime buckets, `generate_head_to_head()` → `logs/performance/head_to_head.md` (WR/expectancy/PF, mechanical vs Claude; "INSUFFICIENT DATA" until ≥20/source). Fixed partial-eval dedup to key on `(symbol, source)`.

**Phase 3 — expand + harden signal library:**
- `historical_backtester.py`: new candle-only signals `failed_breakout_long/short`, `liquidity_sweep_long/short` + confluence-`*_stacked` variants (min_confirms sweep); generic slow factory path (`_eval_combo`) so signals without a hand-vectorized sweep are still optimize/validate-able; walk-forward validation (`run_walkforward`, `--walkforward`/`--wf-windows`, `_slice_arrays`). (No funding_squeeze/post_liquidation — backtester has no funding/OI columns.)
- Real 4h+1h validation across 15 symbols → **promoted `failed_breakout_short` LIVE (4h-only)** into `_check_validated_signals` (test +0.120R, N=75, 100% robust; buffer_atr=0.25/rsi_gate=45/2.0R). Uses a structural stop → carries explicit `stop_price` honored by `mechanical_setups`. Confluence-stacking helped on 4h (+0.667 vs +0.120) but stacked overfit on 1h → held. `failed_breakout_long`/`liquidity_sweep_*` rejected (overfit).

**Verification:** unit tests + mocked/synthetic integration tests all green; real-data validation run. Committed `3fada87`. Still shadow mode — Telegram delivery behavior unchanged.

### 2026-07-13 (v11.3) — Self-Learning De-Noise + Core-Logic De-Inversion

**Context**: Audit (`AUDIT_2026-07-13.md`) of the full flow found the system stuck in a bad-logic loop AND running on inverted premises. Evidence (237 trades): 4/4 TF confluence is the WORST bucket (18% WR, −0.36R avg) while 3/4 is the only edge (+0.01R); rank-1 picks lose (−19.7R) vs rank-2 (+2.8R); trend_pullback was crowned "BEST TYPE" on WR despite −20.7R net; longs run 29%/−33R (the entire net loss). The learning loop amplified noise: ~120 free-text rule IDs across 60 setups (n=1–3 each), 20 delta insights that never expired (0 confirmed/0 expired), openly contradicting each other (ADA 3×, BTC-anchor 2×, risk_off shorts-only→no-trade). Regime was written at file level but read per-record → 100% defaulted, so regime learning was fiction.

**Fixes (Tier 0 + Tier 2 + hard long gate):**
- **De-noise the loop**: canonical rule taxonomy (`config.CANONICAL_RULES`, 28 IDs) — Claude may only cite these; non-canonical IDs dropped on save (`main.py`) and ignored in stats. Delta insights capped at `MAX_ACTIVE_DELTA_INSIGHTS=6`, stale-expire after 2× threshold, removed the dangerous auto-graduate-to-confirmed. Delta trigger raised 15→25 trades. Purged all 20 contradictory insights.
- **Expectancy over win-rate**: BEST-TYPE, EFFECTIVE/INEFFECTIVE-rules, and regime rules now gate on `avg R:R` sign + `RULE_MIN_SAMPLE=20` / `REGIME_RULE_MIN_TRADES=20` (regimes below threshold emit a soft NEEDS-DATA note, not a hard block — mirrors the direction safeguard).
- **De-invert core logic**: new `by_confluence` bucket + "3/4 CONFLUENCE BEATS 4/4" rule; killed the false "label high-confidence with 4/4" instruction and stale "require 4/4" texts. **Rank de-trust**: hard rule (prompt + `validate_setups`) that a 4/4-confluence setup may never be ranked #1 (rank-1 lost −19.7R, 4/4 bucket −0.36R exp).
- **Validated on history**: replaying the shipped gates over 237 trades moves the book from −34R/PF 0.75 → ≈−13R/PF 0.87, WR 30%→33% (the long gate removed the 20 worst longs at −0.544R each). See `AUDIT_2026-07-13.md` §C.
- **Hard long structural gate**: longs require volume_confirmed AND `tf_confluence≥3` (`LONG_MIN_CONFLUENCE`) AND a stated 2-TF higher-low (prompt) — enforced in `validate_setups`. Confluence floor `≥3` extended to BOTH directions (2/4 loses in longs and shorts).
- **Regime-aware long cap** (`LONG_CAP_BY_REGIME`): risk_off/cautious ≤1 long, neutral ≤2, risk_on ≤5. Longs are the entire net loss (29% WR / −33R over 181 trades); shorts ~breakeven. The excess-long trades this removes are −0.191R exp / −13R over 68 trades. Serves regime-adaptivity + win rate.
- **Fix regime plumbing**: regime stamped per eval result + per setup; `by_regime` prefers per-result. Historical backfilled by rebuilding `lifetime_stats.json` from all 89 eval files.
- Strategic rules went from 34 (20 base + 14 contradictory delta) → 13 clean, non-contradictory, expectancy-gated rules. Pre-audit artifacts backed up in `logs/performance/_pre_audit_bak/`.

**Forward-measurement tooling (how we'll know if v11.3 actually worked):**
- `logs/performance/version_markers.json` records the v11.3 cutover (237 trades, baseline 30.4% WR / −0.144R / PF 0.75, targets: ≥34% WR & ≥0 expectancy over 20 trades).
- `weekly_eval.py::_version_validation_line()` prints a rule-0 verdict at the top of `strategic_rules.md` every `eval-scan`.
- `backtester.py::report_version_segments()` (`python backtester.py --version`, also wired into `backtest` Step 3b) splits trades PRE vs POST v11.3 (POST = trades carrying `interest_score`), compares WR/expectancy/PF, prints `UNPROVEN→VALIDATING→VALIDATED/NOT-VALIDATING`, and audits POST for gate violations (confluence<3, 4/4-at-rank1 — expect 0).
- **CRITICAL for future sessions**: the monthly `backtest` (signal-formula validation + eval combo) does NOT test v11.3's *selection* logic — it reads the 237 pre-v11.3 trades and validates mechanical formulas v11.3 never touched. v11.3's gates are FORWARD selection; the ONLY way to validate them is `eval-scan` scoring new picks → the version segment. As of 2026-07-13 the verdict is `UNPROVEN` (0 v11.3 trades evaluated; ADA/XRP shorts from the first v11.3 scan still open, need ~2 days + an `eval-scan`).

**Files**: config.py, main.py, weekly_eval.py, analyzer/prompts.py, fetchers/bybit_data.py (interest_score), backtester.py + historical_backtester.py (version segment), CLAUDE.md, progress.md, AUDIT_2026-07-13.md, logs/performance/version_markers.json. No R:R-floor change, no execution path, no expanded perms. Commits: aa66077 (v11.3 core), 02097c7 (version segment report).

### 2026-07-12 (v11.2) — Execution Overhaul: T1→T2 Floor Relocation, Long Volume Gate, +0.3R Trail

**Context**: With 237 evaluated trades (30% WR, −34R, PF 0.75), re-ran `backtester.py` to quantify fixes for the long-standing execution leak. Diagnosis held: **direction is right 64% of the time (avg MFE 1.03R) but targets sit past the average excursion** — trades reach ~1R, never tag T1, reverse, and pay the full −1R stop. Three fixes implemented and backtested; #4 (regime tightening) scoped out for now.

**1. T1 is now a partial-profit level; the 1.5:1 floor moved to T2** (`analyzer/prompts.py`, `main.py::validate_setups`)
- The old prompt *pinned* `predicted_rr` (R:R to T1) at exactly 1.5 — the leak itself. Since avg MFE is only 1.03R, a 1.5R T1 was unreachable (T1 hit rate 31%).
- **New rule: T1 at 0.75–1.0R (predicted_rr 0.75–1.0), and the 1.5:1 minimum-edge floor now lives on target_2** (the reward leg). Risk framework intact — not weakened, relocated.
- `validate_setups()` now enforces both: flags `predicted_rr > 1.1` (T1 too far) AND computes R:R to T2, flagging `< 1.4` (edge floor). JSON schema example + notes updated.
- **Backtest**: current blended −24.8R → **T1@0.75R = +5.2R (+30R)**; T1@1.0R = −9.1R. 0.75R would have hit 54% vs current 31%. Flips the whole book positive.

**2. Long volume gate + long blacklist** (`analyzer/prompts.py`, `main.py::validate_setups`)
- Longs = 52/181 (−33.2R) vs shorts 20/56 (−0.9R) — longs are essentially the entire loss. But the real discriminator is volume, not direction: longs **without** volume = −0.24R expect / PF 0.60; longs **with** volume = **+0.15R / PF 1.25** (`vol_confirmed + rank≤3 + long` → +0.39R / PF 1.70).
- **New rule: every long MUST have `volume_confirmed=true`, in every regime.** Validator rejects volume-less longs. This is the `vol_confirmed` slice v11.1 flagged but deferred (Goodhart risk, n=25) — now acted on at n=237.
- Long blacklist (deeply negative history, shorts still allowed): ENA/ETH/HBAR/WLD/HYPE/ONDO/LAB.

**3. Eval model: +0.3R trail replaces bare breakeven** (`weekly_eval.py::evaluate_setup`)
- Old model returned the runner all the way to breakeven (0R). 18 BE-stops gave back MFE of 1.0–2.2R — structural winners handed back to zero.
- **New model: once price runs 1.0R in profit, the stop tightens to +0.3R (not BE).** Worst case after 1R is +0.3R. Uses prior-candle MFE (no intracandle look-ahead). New `trail_stop_hit` field + `partial_profit.trail_stops` counter. Prompt position-management guidance updated to match.
- **Backtest (floor-at-+0.3R-after-1R model)**: −34R → **+2.2R (+36R)**, 44 trades rescued (22 were full −1R stops, 22 were BE-to-zero).
- Overlaps #1 (same "reached 1R then reversed" bucket) — the two do not add linearly.

**Two free findings surfaced (not yet acted on)**: (a) 3/4 TF confluence *beats* 4/4 — the "4/4 = high confidence" mapping is inverted (4/4 = already-extended = late entry); noted in prompt. (b) `risk_off` loses in both directions (shorts 0/5, longs mixed) — regime gate should be zero setups in risk_off; deferred to the #4 regime pass.

**Verification**: all files compile; trail model unit-tested through real `evaluate_setup` on synthetic klines (ran-1.1R-then-reversed → +0.3R rescue; T1-hit-MFE<1 → BE preserved; dead-on-arrival → −1R intact); validator 6/6 cases correct. Live `scan` ran clean (exit 0, zero violations): 2 shorts, both `trend_pullback`, T1 at 0.88–0.89R / T2 at 1.57–1.72R — T1 placement fix visibly working vs the old 1.5R.

**Note**: #3 only affects NEW evals going forward (existing eval JSONs keep old scores unless re-run). Effect proves out as these setups resolve under `eval-scan`.

### 2026-07-06 (v11.1) — Backtest Re-Validation + Root-Cause Analysis + Entry-Indicator Instrumentation

**Context**: Re-ran the `backtest` pipeline (monthly re-validation) on fresh 15-symbol data, then dug into why the live system is net-losing over 206 evaluated trades. A proposed prompt fix was rejected after a data double-check; shipped instrumentation instead so the next round can be decided by evidence.

**1. Backtest reconciliation — updated live validated signals** (`fetchers/bybit_data.py::_check_validated_signals`)
- The Jul-2026 re-run changed which formulas hold out-of-sample. Reconciled the hardcoded live set to match:
  - `rsi_rejection_short` — kept (★ STRONG both TFs: 4h test +0.44, 1h test +0.81)
  - `macd_momentum_long` — kept (confirmed both TFs: 4h +0.25, 1h +0.59)
  - `trend_pullback_short` — **gated to 4h ONLY** (4h test +0.28, N=111, 100% robust; 1h now rejected as overfit, all variants negative test exp)
  - `macd_momentum_short` — **REMOVED** (degraded to overfit on BOTH TFs — was actively injecting a losing signal into Claude's context every scan)
- Refreshed docstring + `historical:` strings to new test numbers. CLAUDE.md architecture/data-flow/glossary updated to describe the 3-signal set and monthly re-validation cadence.

**2. Root-cause analysis of the net-loss (206 triggered trades: 29% WR, −0.166R, PF 0.72)**
- **Direction is right 61% of the time** (MFE ≥0.5R) — the reads are good. The leak is execution.
- **One-trick pony**: `trend_pullback` = 175/206 (85%) of all trades; runs −0.116R, 54% stop rate. System performance ≈ trend_pullback performance.
- **Stop shakeout is the dominant leak**: 57% hit stop; ~34 trades (17%) eventually ran ≥1.0R in the predicted direction but were stopped out first (MFE≥1.0R = 42% vs sim-T1@1.0R-before-stop = 25%).
- **Confidence is anti-predictive**: `high` = 22% WR (worst, 78% stop), `low` = 32% (best).
- **tf_confluence runs backwards for trend_pullback**: 4/4 = 17% WR (worst), 3/4 = 36% (best), 2/4 = 22%. More alignment → worse (chase signature).

**3. Proposed prompt edits REJECTED after double-check** (not implemented)
- Edit A (make trend_pullback "earn" its label via strict ADX>25 / near-EMA20 / MACD gate) and Edit B (gate "high" confidence on a fired backtested signal) were drafted, then killed:
  - **Edit B is inert**: confidence is a pure label — never gates selection or drops a setup (confirmed: no confidence filter in `main.py`/`claude_client.py`; `weekly_eval.py` scores ALL output setups). Win-rate impact = 0.
  - **Edit A unproven / contradicted**: the only logged strictness proxy (tf_confluence) runs backwards; the +0.28R justifying the strict gate is from the mechanical backtester (different population from Claude's discretionary label); and setup records store NO entry indicators, so the thesis is unmeasurable with current data.

**4. Instrumentation added** (`main.py::enrich_with_entry_indicators`, new helper)
- Every saved setup now carries an `entry_indicators` block: 4h + 1h `{adx, rsi, macd, macd_hist, trend, ema20_dist_atr, range_pct}` + `backtested_signal` (which validated signal fired for that symbol/direction, or null).
- Values pulled from `market['technicals']` at save time. **Zero tokens, changes no behavior.** Missing-symbol setups are skipped gracefully.
- Purpose: unblock the strict-gate thesis. After ~15-20 new trades carrying this data are eval-scored, we can finally test whether stricter trend_pullbacks (and backtested-signal-backed setups) actually win — see "What's Next".

**Decisions deferred (thin data)**: `vol_confirmed` is the only slice that flips positive (long+vol_confirmed +0.204 vs long alone −0.172), BUT it's Claude-self-reported (Goodhart risk) and n=25. Left untouched until more data accumulates.

### 2026-07-03 (v11.0) — Historical Backtester + Empirically Validated Signal Pre-Filters

**Problem**: Claude was generating all trade setups from scratch using indicator data + knowledge files, but there was no empirical validation of WHICH indicator combinations actually predict price movement. The system had no way to distinguish real patterns from noise. Some of Claude's "best" setups (rank #1) were actually the worst performers (22.8% WR vs 34% for rank #2). Direction was right 63% of the time (MFE ≥ 0.5R) but targets were too far — an execution problem, not an analysis problem.

**Solution**: Built a complete backtesting pipeline that tests mechanical signal rules against historical Bybit data, optimizes parameters via grid search, and validates findings with train/test split to eliminate overfitting. Only formulas that pass out-of-sample validation on BOTH 1h and 4h timeframes across 15 symbols are integrated into the screener.

**4 New Components:**

**1. What-If Backtester** (`backtester.py`, new file)
- Reads all 185 evaluated trades from `logs/evaluations/` + `logs/setups/`
- Sweeps: T1 distance, filters (confidence/direction/regime/rank/type/confluence), regime limits, symbol blacklists
- Auto-discovers best filter combinations (tested 100+ combos)
- Reports: baseline stats, dimension breakdowns, T1 sweep, rank cutoff, regime limit sweep, symbol report, MFE analysis, combined filter discovery, actionable findings
- Key finding: T1 at 0.75R saves 26 losing trades → +20R blended sum improvement
- Zero Claude tokens, runs in <1 second

**2. Historical Strategy Backtester** (`historical_backtester.py`, new file)
- Fetches 1000 candles per symbol from Bybit (1h = 42 days, 4h = 167 days), caches locally in `logs/backtest_cache/`
- 12 mechanical signal rules defined from knowledge files: trend_pullback (long/short), range_reversion (long/short), volume_breakout (long/short), ema_crossover (long/short), macd_momentum (long/short), rsi_bounce/rejection
- Each signal uses: RSI, EMA 20/50, ADX, MACD, ATR — same indicators already computed by the screener
- Forward evaluation engine: for each fired signal, checks forward candles for target/stop hit, computes actual R:R and MFE
- Initial test on 6 coins, 1h: 574 signals → shorts outperform longs (+0.142 vs -0.018 expectancy)
- Zero Claude tokens, reuses cached kline data

**3. Parameter Sweep Optimizer** (`--optimize` flag in historical_backtester.py)
- Parameterized signal factories for each signal type (tunable: RSI range, ADX threshold, ATR stop multiplier, EMA proximity, volume requirement, MACD confirmation)
- Fast numpy-based evaluation engine: sweeps 2,048 parameter combos × 5 target levels in ~30 seconds per signal
- Sensitivity analysis: shows which parameters matter most (e.g., `require_macd=True` consistently outperforms `False`)
- Grid search across all 10 signal types with parameter grids defined per signal

**4. Train/Test Validation + Robustness Scoring** (`--validate` flag)
- Splits cached data 60/40: optimizes parameters on train half, evaluates on test half
- If test expectancy drops to 0 or negative → overfit, discard
- Robustness score: checks if neighboring parameter values also have positive expectancy
- Run on 15 symbols across BOTH 1h and 4h timeframes for cross-TF confirmation
- **Result: 4 out of 8 signal types were overfit → discarded. Only 4 passed cross-TF validation.**

**Validation Results (15 symbols, 60/40 train/test split):**

| Signal | 4h Test Expect | 1h Test Expect | Robust | Verdict |
|---|---|---|---|---|
| rsi_rejection_short | +0.362 | +1.100 | 67-100% | **CONFIRMED** |
| macd_momentum_long | +0.500 | +0.389 | 67-100% | **CONFIRMED** |
| macd_momentum_short | +0.357 | +0.157 | 86-100% | **CONFIRMED** |
| trend_pullback_short | +0.080 | +0.151 | 100% | **CONFIRMED** |
| trend_pullback_long | -0.149 | -0.529 | — | **OVERFIT → REJECTED** |
| range_reversion_short | -0.286 | +0.154 | — | **1h only → REJECTED** |
| range_reversion_long | -0.250 | -0.423 | — | **OVERFIT → REJECTED** |
| rsi_bounce_long | -0.217 | +0.397 | — | **1h only → REJECTED** |

**5. Integration into Screener Pipeline** (`bybit_data.py`, `claude_client.py`)
- New `_check_validated_signals()` in `bybit_data.py`: checks 4 confirmed formulas on each coin's 1h and 4h candles during `get_multi_tf_indicators()` — zero extra API calls
- Validated signal parameters (cross-TF consensus):
  - `rsi_rejection_short`: RSI was >75, recovering below 72, 2.0 ATR stop, target 2.0R
  - `macd_momentum_long`: MACD hist flips positive, EMA20>EMA50, ADX>20, RSI 35-65, 1.5 ATR stop, target 1.5R
  - `macd_momentum_short`: MACD hist flips negative, EMA20<EMA50, ADX>15, RSI 30-55, 1.0 ATR stop, target 1.5R
  - `trend_pullback_short`: EMA20<EMA50, RSI 50-70, near EMA20, MACD negative, ADX>15, 1.5 ATR stop, target 2.0R
- New `BACKTESTED SIGNALS` section injected into Claude's user content when signals fire
- Claude sees: symbol, signal name, direction, target, stop, historical WR/expectancy
- Claude is told to PRIORITIZE validated signals, not override their direction
- Token impact: ~50-170 tokens per signal (typically 0-3 per run, <1% of total budget)

**What stays the same:**
- Claude still makes final selection — validated signals are guidance, not override
- Eval system tracks validated setups normally → we'll see if WR improves over weeks
- No new API calls, no new dependencies, no changes to main.py
- All existing knowledge files, regime detection, streak detection unchanged

**Usage:**
```bash
# What-if backtester (existing eval data)
python backtester.py                              # Full report
python backtester.py --t1-sweep                   # Just T1 analysis
python backtester.py --combo                      # Best filter combos

# Historical backtester (Bybit kline data)
python historical_backtester.py                   # Default: 6 coins, 1h, fixed signals
python historical_backtester.py --interval 240    # 4h timeframe
python historical_backtester.py --optimize all    # Parameter sweep all signals
python historical_backtester.py --validate all    # Train/test validation
python historical_backtester.py --full            # Full pipeline: 4h + 1h validate + eval combos (recommended)

# Screener (validated signals now included automatically)
python main.py                                    # scan as usual — validated signals injected if they fire
```

**Terminal shortcuts** (defined in `~/.zshrc`):
- `scan` — nightly screener (daily)
- `eval-scan` — weekly evaluation + delta analysis
- `backtest` — full backtest pipeline: validate 4h + 1h + eval combos (monthly)
- `trade` — manual trade logger
- `pulse` — momentum pulse (runs automatically on GitHub Actions)
- `quarterly-scan` — deep analysis (optional — superseded by `backtest` + delta analysis)

**Recommended workflow:**
- **Daily:** `scan` (or let launchd run it at 9pm)
- **Weekly:** `eval-scan` (scores past setups, updates rules, triggers delta analysis)
- **Monthly:** `backtest` (re-validates signal formulas with fresh market data)

**Cost impact**: Zero for backtesting tools (pure Python + cached Bybit data). Signal detection in live pipeline: zero extra API calls, ~100-200 tokens per run in Claude prompt. Total monthly cost unchanged.

---

### 2026-06-25 (v10.1) — Self-Learning System: Delta Analysis, Reasoning Capture, Regime Tracking

**Problem**: The system's feedback loop was shallow — it tracked WHAT failed (aggregate win rates by type, confidence, rank) but not WHY (which rules Claude applied, under what market regime). The quarterly deep analysis ran every ~3 months, far too slow for meaningful self-improvement. There was no mechanism to verify whether insights from past analyses actually helped.

**6 Improvements:**

**1. Reasoning Capture in Setup JSON** (`analyzer/prompts.py`)
- New `reasoning` field in every setup: `rules_applied` (list of rule IDs) + `key_factor` (one-line primary driver)
- Example: `{"rules_applied": ["trend_pullback_priority", "btc_bearish_guard"], "key_factor": "4h pullback to EMA20 with volume surge"}`
- Carried through to eval results → tracked in `lifetime_stats.json::by_rule_applied`
- Enables rule-level attribution: "When Claude cited `ada_priority`, did those setups win more?"

**2. Regime Tagging** (`main.py`, `weekly_eval.py`)
- Market regime (`risk_off`/`cautious`/`neutral`/`risk_on`) saved in both setup records and eval records
- Tracked in `lifetime_stats.json::by_regime`
- Enables regime-specific learning: "Do trend_pullback longs work in cautious regime?"

**3. Delta Analysis — Automated Self-Learning** (`weekly_eval.py`, `config.py`)
- Auto-triggers after every `eval-scan` when 15+ new evaluated trades have accumulated
- Calls Claude to: (a) grade previous insights as EFFECTIVE/INEFFECTIVE/INCONCLUSIVE, (b) find 2-5 new patterns
- Insight lifecycle: `experimental` (new, use as guidance) → `confirmed` (graded effective, follow strictly) → `expired` (graded ineffective, removed)
- Registry: `logs/performance/rule_registry.json` tracks insight history and win rate snapshots
- Replaces the slow quarterly cadence — faster feedback loop without any new commands
- Cost: ~12k input + 1.5k output tokens per analysis (far less than nightly scan)
- Config: `DELTA_ANALYSIS_TRADE_THRESHOLD = 15`, `DELTA_ANALYSIS_MIN_TRADES = 20`

**4. Regime-Aware Strategic Rules** (`weekly_eval.py::generate_strategic_rules()`)
- New per-regime performance rules: surfaces win rate per regime (e.g., "CAUTIOUS REGIME LOSING: 3/20, 15% WR")
- New rule-applied effectiveness rules: surfaces which reasoning rules correlate with wins/losses

**5. Post-Scan Python Validation** (`main.py::validate_setups()`)
- Pure Python (zero tokens) — runs after Claude's output is parsed, before saving
- Checks: setup count vs regime limit, valid types/directions/timeframes, predicted_rr cap (1.5), duplicate symbols, direction requirements per regime
- Violations logged as warnings — does not block saving (eval can still track outcomes)

**6. Delta Insights in Strategic Rules** (`weekly_eval.py`)
- Active delta insights appended to `strategic_rules.md` under `## Delta Insights (Self-Learning)`
- Status markers: `[?]` = experimental (guidance), `[✓]` = confirmed (follow strictly)
- Expired insights auto-removed from rules
- Old quarterly section replaced by delta insights (quarterly_analysis.py still available for manual deep-dives)

**Workflow unchanged**: `scan` daily + `eval-scan` weekly. Delta analysis piggybacks on eval-scan when threshold is met. No new commands needed.

**What the eval tracks (new):**
- Per-regime win rate (`by_regime`)
- Per-rule-applied win rate (`by_rule_applied`)
- Insight effectiveness (graded by delta analysis)
- Setup validation violations (logged as warnings)

**Cost impact**: ~250 extra output tokens per nightly scan (reasoning field). Delta analysis: ~13.5k tokens every ~15 trades (~2 weeks). Post-scan validation: 0 tokens.

---

### 2026-06-17 (v10.0) — Extended Thinking + MACD & SMA200 Indicators

**Problem 1: Telegram flooded with working notes, not actionable briefs.**
Claude was writing 300+ lines of pre-analysis reasoning (candidate scanning, rule checking, R:R calculations) directly in its output, consuming all 8k output tokens before the actual formatted brief was produced. Telegram received raw thinking instead of trade setups.

**Problem 2: Missing momentum and long-term trend indicators.**
No MACD for momentum confirmation/divergence detection. No SMA200 for macro trend filtering on the daily timeframe.

**4 Changes:**

**1. Extended Thinking Enabled** (`analyzer/claude_client.py`, `config.py`)
- Enabled Anthropic's extended thinking API feature (`thinking.type: "enabled"`)
- Claude's reasoning now goes into a separate `thinking` block (budget: 10k tokens via `THINKING_BUDGET`)
- Only `text` content blocks are extracted for the brief — thinking blocks are never sent to Telegram
- `max_tokens` = `MAX_TOKENS_OUTPUT` (8k) + `THINKING_BUDGET` (10k) = 18k total
- Claude thinks more thoroughly AND the output is cleaner

**2. Pre-Analysis Safety Net** (`main.py`, `analyzer/prompts.py`)
- Added `strip_pre_analysis()` — strips any text before the first `## ` header as a safety net
- Prompt now instructs Claude: "Output ONLY the formatted brief. Do NOT write pre-analysis notes."
- Applied before both archiving and Telegram delivery

**3. MACD Indicator Added** (`fetchers/bybit_data.py`, `analyzer/prompts.py`)
- MACD(12,26,9) computed on all 4 timeframes
- Output: `macd` (momentum direction: >0 bullish, <0 bearish) + `macd_hist` (acceleration: >0 gaining, <0 fading)
- Token impact: ~600 tokens (+3% of input)
- Prompt includes interpretation guide: confirms trends, spots divergences

**4. SMA200 Indicator Added** (`fetchers/bybit_data.py`, `config.py`, `analyzer/prompts.py`)
- SMA(200) computed on 1D only — requires 200+ candles
- 1D kline limit bumped: 60 → 210 candles (same API call count, slightly larger response)
- Only included in output when not NaN (i.e., only 1D data) — zero token bloat on 15m/1h/4h
- Token impact: ~75 tokens (<0.5%)
- Prompt includes interpretation: macro trend filter, dynamic S/R, mean reversion gauge

**Cost impact:** Per-run increases ~60% ($0.15→$0.25 Sonnet) due to thinking tokens, but output quality dramatically improves — Claude now always produces a complete formatted brief instead of exhausting tokens on working notes.

---

### 2026-06-05 (v9.2) — Regime Enforcement Fix + Drop Swing Timeframe

**Problem**: Last 12 eval runs (May 21 - Jun 5) produced 3W/52L = 6% win rate, dragging cumulative WR from 43% to 29.8%. Despite market being risk_off (84% declining, BTC -3%), system kept recommending all-long setups. Analysis revealed: (1) regime limits existed only in system prompt — Claude saw "RISK_OFF" label and metrics in user content but no explicit "max 2 setups" instruction, (2) multiple overlapping limits (regime, streak, loss rate) with no single resolved directive, (3) JSON example showed `predicted_rr: 2.5` while rules said "exactly 1.5", (4) swing trades added overnight risk for no benefit (25% WR vs 30% intraday).

**4 Fixes:**

**1. Explicit Regime Enforcement in User Content** (`analyzer/claude_client.py`)
- Each regime now injects MANDATORY limits directly into user message (not just system prompt)
- risk_off: "MAXIMUM 2 setups, at least 1 SHORT, longs ONLY with 4/4 TF + volume + structural support"
- cautious: "MAXIMUM 3 setups, every long MUST have volume OR 4/4 TF, include 1 SHORT"
- risk_on: "Maximum 5 setups, favor trend-following longs"
- neutral: "Maximum 3 setups, no directional bias"
- Missing regime data now defaults to neutral with explicit max 3 (was silent empty string)

**2. Effective Limit Computation** (`analyzer/claude_client.py`)
- New logic resolves regime limit, losing streak limit, and loss rate limit into ONE number
- Claude sees a single clear directive: `EFFECTIVE LIMIT THIS RUN: MAXIMUM 2 SETUPS`
- Shows the reasoning: "resolved from regime (2) + losing streak (3). Strictest applies: 2"
- "Output more than 2 setups and the entire output is invalid" — removes all ambiguity

**3. Drop Swing Timeframe** (`analyzer/prompts.py`, `weekly_eval.py`, `knowledge/07_watchlist.md`, `knowledge/trading_rules.md`, `config.py`)
- Removed "swing" as a valid timeframe option — only "scalp" and "intraday" allowed
- Data justification: swing was 25% WR (3/9) vs intraday 30% (45/103), and 92% of trades were already intraday
- Reduced overnight/macro risk — crypto is 24/7, geopolitics can nuke positions while sleeping
- Faster eval feedback loop — no more 7-day wait for swing evaluation
- Legacy swing setups in eval files handled gracefully (fall through to 2-day default window)
- Updated: prompts.py (SL/target guidelines, JSON schema, TF options, example), weekly_eval.py (EVAL_WINDOWS), knowledge files (07_watchlist.md, trading_rules.md), config.py (comment)

**4. Prompt Consistency Fixes** (`analyzer/prompts.py`)
- Fixed JSON example: `predicted_rr: 2.5` → `1.5` (was contradicting the "exactly 1.5" rule)
- Regime enforcement language: "ENFORCE" → "LAW — not guidance", pointed to EFFECTIVE LIMIT
- Performance guidance language: removed blanket "apply judgment" escape, now tiered by sample size (50+=mandate, 30-49=strong, <30=hint)
- Short requirement strengthened: in risk_off "shorts should be your DEFAULT direction", added specific short setup types to look for
- Updated MFE stats to 161-trade data (was 141)

**What Claude sees differently (before vs after, in current risk_off market):**

Before:
```
## Market Regime: RISK_OFF
- 84.0% of top 50 coins declining
- BTC 24h: -3.06%
```
(No limits, no direction requirement, no effective max)

After:
```
## Market Regime: RISK_OFF
- 84.0% of top 50 coins declining
- BTC 24h: -3.06%

⚠️ MANDATORY REGIME LIMITS (non-negotiable):
- Output MAXIMUM 2 setups this run. No exceptions.
- At least 1 setup MUST be a SHORT...
- Longs ONLY if 4/4 TF + volume confirmed + structural support...

⚠️ EFFECTIVE LIMIT THIS RUN: MAXIMUM 2 SETUPS
This is the resolved limit from regime (2) + losing streak (3). Strictest applies: 2.
Output more than 2 setups and the entire output is invalid.
```

**Cost impact**: ~+100-200 tokens per run (regime limits section + effective limit section). Well below 2x threshold. No additional API calls.

**Expected impact**: With current risk_off regime + 3 consecutive SLs, the system would output max 2 setups with at least 1 short — instead of 3-5 all-long setups fighting the market. The explicit effective limit removes the ambiguity that let Claude ignore regime constraints.

### 2026-06-02 (v9.1) — Trade Logger CLI + Trade Journal Updates

**Trade Logger Script** (`trade_logger.py`)
- New CLI tool for managing `logs/trades/my_trades.json` without manual JSON editing
- `trade open` — shows recent setups from scanner, pick one by number, enter actual entry/SL/TP. Auto-fills `claude_recommendation` from setup file.
- `trade close` — shows open trades, pick one, enter exit price + reason. Auto-calculates PnL%. Prompts for failure reason on losses.
- `trade list` — shows all trades with win rate and total PnL summary
- Terminal shortcut added: `trade` alias in `~/.zshrc`

**Trade Journal Updates**
- Closed ENJUSDT: SL hit at 0.05964, PnL -1.58% (failure: SL too tight)
- Closed HYPEUSDT: TP hit at 75.025, PnL +3.87% (first win — took profit below recommended T1 of 76.0)
- Current record: 1W / 2L (33% WR), total PnL: -4.80%

**Cost impact**: Zero. Trade logger is a local CLI tool with no API calls.

### 2026-06-01 (v9) — Choppy Market Fix: ADX Trend Detection + Range Setups + BTC Guard + Drought Alert

**Problem**: May 21-Jun 1 produced 2 wins in 39 trades (5% win rate), dragging cumulative WR from 40% to 31%. Deep data analysis revealed 3 root causes: (1) system called "trend_pullback" on ranging coins (e.g., XRP 4h ADX=16, clearly ranging — not trending), (2) kept longing BTC-correlated alts while BTC daily was declining, (3) `recent_losses` counter (15/20 losses) was computed but never injected — only consecutive stop losses triggered alerts.

**Data-driven diagnosis (39 trades, May 21-Jun 1):**
- **31% (12/39) directionally wrong** — MFE < 0.3R, price never moved in predicted direction. All were longs on BTC-correlated alts in a BTC downtrend.
- **33% (13/39) right direction, weak** — MFE 0.3-0.8R. Choppy market whipsawed these.
- **36% (14/39) right direction, wrong setup/target** — MFE > 0.8R but still lost. ALL 14 would have hit T1 at 0.75R. Winners during this period all had INDEPENDENT momentum (NEAR, XLM, INJ — decoupled from BTC).
- XRP recommended 7 times during clear downtrend, all 7 lost.
- 4/4 TF confluence had 0% win rate — all TFs reflected same BTC-driven decline.

**5 Fixes:**

**1. ADX (14) Trend Strength Indicator** (`fetchers/bybit_data.py`)
- New `adx_14` computed per timeframe using Wilder's smoothing method
- ADX < 20 = ranging/choppy (trend-following will fail), 20-25 = weak trend, > 25 = trending
- New `range_pct` — 20-candle high-low range as % of price. < 5% on 4h = tight consolidation, 5-10% = standard range.
- Validated on live data: XRP 4h ADX=16.47 (ranging), DOGE 4h ADX=25.47 (borderline trending), BTC 4h ADX=31.56 (trending)

**2. Choppy / Range Market Rules** (`analyzer/prompts.py`)
- New prompt section teaching Claude how to read ADX and range_pct
- When ADX < 20 on 4h: DO NOT use "trend_pullback" — use range-specific setups instead
- Only trade at range BOUNDARIES (near 20-candle high/low), not mid-range
- Valid range setups: range_mean_reversion, wyckoff_spring, liquidity_sweep, funding_squeeze, failed_breakout
- Quick 4-8h holds: fade at range extreme, target range midpoint
- Max 2 setups when most coins show ADX < 20
- New setup_type `range_mean_reversion` added to JSON enum

**3. BTC Daily Trend Guard** (`analyzer/claude_client.py`, `analyzer/prompts.py`)
- Extracts BTC 1D trend, RSI, and ADX from technicals and injects prominently into user content
- When BTC 1D trend is bearish with RSI < 40: explicit warning that correlated alt longs are HIGH RISK
- Correlated alt longs during BTC bearish daily: REQUIRE 4/4 TF + volume confirmed, otherwise DROP
- "Decoupled" alts (moving opposite to BTC) are still valid — these were the only winners during the streak
- Prompt updated: BTC Correlation Awareness section strengthened with Daily Trend Guard rules

**4. Recent Loss Rate Injection — Drought Alert** (`analyzer/claude_client.py`)
- Activated the previously-unused `recent_losses` counter from `_detect_losing_streak()`
- 15+/20 recent trades lost → SEVERE DROUGHT: max 1-2 setups, prefer range setups, consider 0 setups
- 12+/20 recent trades lost → HIGH LOSS RATE: max 2-3 setups, higher quality bar
- Current state: 15/20 = SEVERE DROUGHT will fire on next run
- This catches broad losing patterns that the consecutive-stop counter misses (one BE stop resets the streak counter, but 15/20 losses is still terrible)

**5. Validation Checklist Updated** (`analyzer/prompts.py`)
- New check #3: "ADX trend check — if 4h ADX < 20, this coin is RANGING. Do NOT label it trend_pullback."
- Failing ADX check → auto-DROP the setup (added to mandatory drop list alongside R:R and dead cat bounce)
- T1 check updated: "In ranging markets, T1 = range midpoint"

**Cost impact**: +1,600 tokens per run (~5.7% increase, from ~28k to ~29.6k). ~$0.10/month. Well below 2x threshold. Breakdown:
- System prompt (cached): +680 tokens (ADX/range rules, BTC guard, validation)
- Market data: +750 tokens (adx_14 + range_pct × 25 symbols × 4 TFs)
- User content: +170 tokens (BTC section + drought alert)

**Expected impact (backtested against May 21-Jun 1 data):**

| Protection Layer | Would Have Fired? | Effect |
|---|---|---|
| ADX < 20 block on trend_pullback | Yes (XRP ADX=16, most alts ranging) | ~20 trades blocked or relabeled to range setups |
| BTC Daily Trend Guard | Depends on EMA cross timing | Correlated alt longs flagged HIGH RISK |
| SEVERE DROUGHT (15/20) | Yes | Max 1-2 setups per run instead of 3-5 |
| Range-boundary-only rule | Yes | Mid-range entries blocked, only range extremes allowed |
| range_mean_reversion type | N/A (new) | Correct labeling for range plays, tracked separately in eval |

Combined: instead of 39 trades with 2 wins, the system would have produced ~8-12 high-quality range-boundary trades or skipped entirely. The 14 trades with MFE > 0.8R could be captured as partial wins with range-aware targets.

### 2026-05-27 (v8) — Losing Streak Root Cause Fix: Cautious Regime + Circuit Breaker + T1 Hard Cap

**Problem**: May 22-25 produced 16 stop losses in 20 trades (5% win rate). All 20 trades were longs in a declining market that was classified as "neutral." Root cause analysis revealed 6 systemic issues: (1) regime detection too lenient — 58% declining + BTC -1.26% should not be neutral, (2) dead cat bounces from oversold daily RSI mislabeled as "trend_pullback", (3) 5 setups per run in low-volume environments, (4) targets at 1.6-2.0R when MFE proves most trades don't reach 1.1R, (5) no circuit breaker for losing streaks, (6) zero shorts despite >50% of coins declining.

**6 Fixes**:

**1. Cautious Regime Tier** (`config.py`, `momentum_pulse.py`)
- New 4th regime tier between neutral and risk_off: `cautious` (soft bearish)
- Triggers: ≥55% declining AND median ≤ -0.5%, OR BTC ≤ -2%, OR ≥50% declining AND BTC ≤ -1.5%
- Claude limited to max 3 setups, longs require volume OR 4/4 TF, must consider shorts
- May 22-25 conditions (58% declining, -0.53% median) would now trigger `cautious` instead of `neutral`
- Config: `REGIME_CAUTIOUS_DECLINE_PCT=55`, `REGIME_CAUTIOUS_MEDIAN_CHANGE=-0.5`, `REGIME_CAUTIOUS_BTC_CHANGE=-2.0`, `REGIME_CAUTIOUS_COMBO_DECLINE=50`, `REGIME_CAUTIOUS_COMBO_BTC=-1.5`

**2. Losing Streak Circuit Breaker** (`analyzer/claude_client.py`)
- New `_detect_losing_streak()` reads recent eval files, counts consecutive stop losses from most recent backward
- 5+ consecutive SLs → LOSING STREAK ALERT injected into Claude's user content: max 2 setups, require volume OR 4/4 TF
- 3-4 consecutive SLs → CAUTION: max 3 setups, increase quality bar
- On May 25, the system would have detected 8 consecutive SLs and fired the alert

**3. Regime Always Injected** (`analyzer/claude_client.py`)
- Previously regime metrics only sent to Claude when non-neutral (to save tokens)
- Now always injected so Claude can see market breadth metrics even in neutral markets
- Enables Claude to make better judgment calls about setup count and direction (~100 extra tokens)

**4. Dead Cat Bounce Detection** (`analyzer/prompts.py`)
- New prompt section: "Dead Cat Bounce Detection (CRITICAL)"
- Teaches Claude the difference between a real trend pullback (daily uptrend → EMA pullback) and a dead cat bounce (daily oversold RSI sub-35 → brief 15m/1h recovery that gets sold into)
- When daily RSI was sub-35 within last 3 candles: any long must be LOW confidence, tighter targets, labeled "recovery_bounce" not "trend_pullback"

**5. T1 Hard Cap + Volume Gate + Short Requirement + Setup Count Limits** (`analyzer/prompts.py`)
- **T1 hard cap**: predicted_rr must be 1.5 (the floor IS the ceiling). No more 1.8, 2.0, 2.5 targets. MFE data (avg 1.08R over 141 trades) proves higher targets are unreachable for most trades.
- **Volume hard gate**: if all symbols show <0.5x volume spike, max 2 setups. Low volume → fewer setups, not 5 setups with caveats.
- **Short requirement**: when >50% coins declining, Claude MUST actively search for at least 1 short. Cannot use "historical short win rate is low" as excuse (sample is only 3 trades).
- **Default max 3 setups** (was effectively 5). Regime-specific: risk_off=2, cautious=3, neutral=3, risk_on=5.
- Updated pre-inclusion checklist with dead-cat-bounce check (#6) and volume gate (#7).

**6. Strategic Rules Updated** (`logs/performance/strategic_rules.md`)
- Rule 1: "STRICT SELECTIVITY" — 2-3 setups default, not 5
- Rule 6 (new): "DEAD CAT BOUNCE TRAP" — May 22-25 specific diagnosis
- Rule 8: "TARGETS TOO FAR — HARD CAP" — predicted_rr must be 1.5
- Rule 9 (new): "VOLUME IS A GATE, NOT A FLAG" — max 2 setups in low volume

**Cost impact**: ~+100 tokens per run (regime section now always sent, streak section ~50-80 tokens when active). Well below 2x threshold. No additional API calls — streak detection reads local eval files.

**Expected impact (backtested against May 22-25 data)**:

| Protection Layer | Would Have Fired? | Effect |
|---|---|---|
| Cautious regime | Yes (58% declining) | Max 3 setups, longs need volume/4TF, consider shorts |
| Losing streak | Yes by May 25 (8 SLs) | Max 2 setups, strict quality gate |
| Volume hard gate | Yes (most symbols <0.5x) | Max 2 setups |
| Dead cat bounce | Yes (daily RSI sub-35 bounces) | All longs flagged LOW confidence |
| T1 hard cap at 1.5R | Yes | ~4-5 trades saved (MFE reached 0.75-1.05R) |
| Short requirement | Yes (>50% declining) | At least 1 short per scan |

Combined effect: instead of 20 trades with 16 SLs, the system would have produced ~4-6 high-quality setups with several shorts mixed in. Even if the same % stopped out, the position count reduction alone would have cut losses by 60-70%.

### 2026-05-25 (v7) — ATH/ATL Exhaustion Setup + Fibonacci Framework + Short Unblock Fix

**Problem**: HYPEUSDT hit ATH at ~$63 with RSI overbought across all 4 timeframes (83/79/64/74). The system correctly detected it via momentum pulse (big_move flag, $711M turnover) and included it in the May 24 scan. Claude flagged it as "DO NOT CHASE" in Risk Flags — but only warned against longs. It did NOT recommend a short, despite textbook exhaustion signals at ATH. HYPE subsequently fell toward the golden pocket (~$35.30). Root cause: (1) `strategic_rules.md` had stale "Avoid short setups" rule from before the v6 safeguard was added — the eval was never re-run to regenerate it; (2) no setup in the playbook covered ATH exhaustion reversals; (3) no Fibonacci retracement framework existed for target placement.

**3 Fixes**:

**1. Strategic Rules Regenerated** (`strategic_rules.md` — user ran `eval-scan`)
- Rule 3 changed from "NO SHORT WINS: Avoid short setups" (hard block) to "SHORT NEEDS DATA: Do NOT avoid short based on this small sample" (permissive)
- New Rule 4: "DIRECTIONAL BLIND SPOT: Only 3 short trades vs 126 long trades. ACTION: When market regime is RISK_OFF, actively consider short setups to build data"
- The v6 safeguard code was correct (`DIRECTION_RULE_MIN_TRADES = 15`, 3 trades < 15 → "NEEDS DATA"), but the rules file was stale from before v6. Re-running eval-scan regenerated it properly.

**2. Setup 8: ATH/ATL Exhaustion Reversal** (`knowledge/06_setup_playbook.md`)
- Replaced the empty Setup 8 slot with a complete exhaustion reversal setup
- Criteria: price at ATH + RSI >75 on 2+ TFs + volume divergence + rejection candle + parabolic approach
- Entry: on rejection confirmation (shooting star, bearish engulfing), never before the turn
- Stop: above ATH wick extreme + 0.5-1% buffer
- T1: 0.618 Fibonacci golden pocket of the swing that produced the ATH
- T2: 0.786 Fibonacci or prior 4H/1D structure support
- Confidence boosters: crowded funding (>0.03%), 3/4+ TF overbought, BTC divergence
- Includes ATL mirror for long setups (inverse logic)
- Explicit safeguard: "This is NOT 'shorting because it went up a lot'" — requires multi-TF exhaustion confirmation
- Updated "Setups to AVOID" #2 to reference Setup 8 exception

**3. Fibonacci Retracement Framework** (`knowledge/03_market_structure.md`)
- Added "Fibonacci Retracement Levels" subsection under Support & Resistance
- Key levels documented: 0.382, 0.5, 0.618 (golden pocket), 0.786 with descriptions
- Golden pocket zone (0.618–0.65) highlighted as highest-probability reversal area
- Usage: target for mean reversion setups (Setup 8 T1), entry zone for trend pullbacks
- How to draw, crypto-specific reliability (self-fulfilling), confluence rules
- Cross-references Setup 8 for target usage

**Cost impact**: Zero. Changes are in knowledge files that are already loaded every run (~16.7k tokens cached). Setup 8 adds ~400 tokens to the knowledge section, well within the existing cached block.

**Expected impact**: On the HYPE scenario specifically — Claude would now: (1) not be blocked from shorts by strategic rules, (2) match HYPE's multi-TF overbought RSI + ATH against Setup 8 criteria, (3) recommend a short with T1 at the 0.618 golden pocket (~$35.30), (4) set stop above the ATH wick with tight risk. More broadly, any coin hitting ATH/ATL with exhaustion signals will now be a candidate for mean reversion setups.

### 2026-05-24 (v6) — Market Regime Detection + Short Enablement

**Problem**: May 21-22 produced 13 consecutive long-only trades that ALL hit stop loss (-1.0R each). The market reversed into a broad sell-off after a strong May 20, but the system had no concept of overall market direction — it analyzed each coin in isolation and kept recommending longs into a falling market. Additionally, a self-reinforcing feedback loop permanently blocked shorts: only 3 shorts were ever recommended (0% WR on tiny sample), so `strategic_rules.md` said "Avoid short setups", preventing Claude from ever trying shorts, preventing shorts from accumulating data.

**3 Features**:

**1. Market Regime Detection** (`momentum_pulse.py`, `config.py`)
- New `detect_market_regime()` function aggregates the same 50 tickers already fetched (zero extra API calls)
- Classifies market as `risk_off` (bearish), `neutral`, or `risk_on` (bullish) using 5 aggregate metrics:
  - % of coins declining (breadth), median 24h change, BTC 24h change, avg funding rate, large decline count
- Classification thresholds (tunable in config, updated v8 to 4-tier):
  - `risk_off`: ≥70% declining AND median ≤ -2%, OR BTC ≤ -4%, OR ≥60% declining AND BTC ≤ -3%
  - `cautious` (v8): ≥55% declining AND median ≤ -0.5%, OR BTC ≤ -2%, OR ≥50% declining AND BTC ≤ -1.5%
  - `risk_on`: ≤30% declining AND median ≥ +2%, OR BTC ≥ +4%, OR ≤40% declining AND BTC ≥ +3%
- Regime saved in both `hot_list.json` (for main scan) and `last_snapshot.json` (for transition detection)
- Telegram alert sent on regime transitions (e.g., "MARKET REGIME: NEUTRAL → RISK OFF")
- Coin-level alerts now show current regime context when non-neutral

**2. Regime-Aware Analysis** (`analyzer/prompts.py`, `analyzer/claude_client.py`, `fetchers/bybit_data.py`)
- `_load_hot_list()` now returns `(coins, market_regime)` tuple
- `get_full_market_snapshot()` passes `market_regime` through to Claude
- `claude_client.py` injects a "Market Regime" section into user content when non-neutral (~100 tokens)
- System prompt gains "Market Regime Awareness" instructions (~200 tokens, cached):
  - **RISK_OFF**: Be skeptical of longs (require 4/4 TF confluence), actively look for shorts, max 2 setups
  - **RISK_ON**: Favor trend-following longs, shorts only with clear distribution
  - **NEUTRAL** (no section): Standard analysis without directional bias

**3. Short Avoidance Feedback Loop Fix** (`weekly_eval.py`, `config.py`)
- Direction "avoid" rules now require `DIRECTION_RULE_MIN_TRADES = 15` trades (was 3)
- With <15 trades and 0% WR: rule says "NEEDS DATA — do NOT avoid based on small sample" instead of "Avoid"
- New "DIRECTIONAL BLIND SPOT" rule: when shorts <10 and longs >30, explicitly tells Claude to consider shorts during RISK_OFF to build data
- This breaks the permanent lock-out cycle: 3 losing shorts → "avoid shorts" → never try shorts → shorts stay at 0%

**Config additions** (`config.py`):
- `REGIME_BEARISH_DECLINE_PCT = 70`, `REGIME_BEARISH_MEDIAN_CHANGE = -2.0`, `REGIME_BEARISH_BTC_CHANGE = -4.0`
- `REGIME_BEARISH_COMBO_DECLINE = 60`, `REGIME_BEARISH_COMBO_BTC = -3.0`
- `REGIME_BULLISH_DECLINE_PCT = 30`, `REGIME_BULLISH_MEDIAN_CHANGE = 2.0`, `REGIME_BULLISH_BTC_CHANGE = 4.0`
- `REGIME_BULLISH_COMBO_DECLINE = 40`, `REGIME_BULLISH_COMBO_BTC = 3.0`
- `DIRECTION_RULE_MIN_TRADES = 15`

**Cost impact**: ~+30-200 tokens per run (regime prompt is cached; data section only injected when non-neutral). Well below the 2x threshold. Regime detection itself is zero cost (uses same Bybit data already fetched). GitHub Actions workflow unchanged.

**Expected impact**: During the May 21-22 sell-off, the regime detector would have classified the market as `risk_off` (BTC dropped >4%, >70% of coins declining). Claude would have been instructed to limit to 2 setups, be skeptical of longs, and actively look for shorts — instead of producing 13 long-only setups that all hit stop loss.

### 2026-05-21 (v5) — Momentum Pulse: Intra-Day Momentum Detection via GitHub Actions

**Problem**: The system only scanned 1-2x daily. Fast-moving coins (like HYPE's +15.8% spike) were missed entirely because they started moving between scans. By the time the nightly scan ran, the move was already extended. The static watchlist (BTC/ETH/SOL) couldn't adapt to new momentum.

**3 Features (all zero Claude cost)**:

**1. Momentum Pulse Scanner** (`momentum_pulse.py`, new file)
- Standalone script that runs every 4 hours on GitHub Actions (free tier, ~135 min/month of 2,000 min quota)
- Single Bybit API call per run — fetches 50 tickers, compares against previous snapshot
- Three detection criteria (any one triggers a flag):
  - **Big move**: >8% price change AND >$200M turnover
  - **Volume acceleration**: turnover >3x the previous pulse (detects ramping volume before it's obvious)
  - **Funding squeeze**: |funding| >0.05% AND price moving >3%
- Saves flagged coins to `logs/momentum/hot_list.json` (48h auto-expiry)
- Saves snapshot to `logs/momentum/last_snapshot.json` for next comparison
- Sends Telegram alert immediately for newly flagged coins
- First run caught: HYPEUSDT (+15.8%), ZECUSDT (+15.6%), BSBUSDT (+23.2%)

**2. Dynamic Watchlist — Hot List Integration** (`fetchers/bybit_data.py`)
- `get_full_market_snapshot()` now loads `hot_list.json` at the start via `_load_hot_list()`
- Hot list symbols merged into watchlist alongside BTC/ETH/SOL
- Hot list coins bypass disqualification filters (same protection as static watchlist)
- Expired entries (>48h) automatically pruned on load

**3. Volume Acceleration Bonus in Pre-Filter** (`fetchers/bybit_data.py`)
- `_ticker_interest_score()` now accepts optional `hot_map` parameter
- Coins on the hot list with volume acceleration >2x get +2 bonus points
- Coins with >5x acceleration get +4 bonus points
- This prioritizes coins that are ramping up even if their absolute metrics are moderate

**GitHub Actions Deployment** (`.github/workflows/momentum_pulse.yml`)
- Runs on `cron: '0 */4 * * *'` (every 4h UTC) + manual trigger via `workflow_dispatch`
- Secrets stored as GitHub repository secrets (TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID) — no Bybit key (public data only)
- Auto-commits `hot_list.json` and `last_snapshot.json` back to the repo
- `scan` alias updated to `git pull` first, so local runs get the latest hot list

**Security Hardening**
- Scrubbed `screener_session.session`, `.DS_Store`, and all `__pycache__/*.pyc` files from entire git history using `git-filter-repo`
- Enhanced `.gitignore`: added `__pycache__/`, `*.pyc`, `venv/`, `.DS_Store`, `screener_session.session`
- Fixed error handlers in `telegram_bot.py` and `momentum_pulse.py` to print only status codes, not full `r.text` (prevents metadata leakage)
- All secrets verified: no hardcoded values in any `.py` file, GitHub Actions uses `${{ secrets.X }}` only

**New terminal shortcuts** (`~/.zshrc`):
- `scan` — now includes `git pull --quiet` to sync hot list before running
- `pulse` — run momentum pulse locally

**Config additions** (`config.py`):
- `MOMENTUM_PULSE_EXPIRY_HOURS = 48`
- `MOMENTUM_BIG_MOVE_PCT = 8.0`, `MOMENTUM_BIG_MOVE_TURNOVER = 200M`
- `MOMENTUM_VOLUME_ACCEL_THRESHOLD = 3.0`
- `MOMENTUM_FUNDING_EXTREME_PCT = 0.05`, `MOMENTUM_FUNDING_MOVE_PCT = 3.0`

**Cost impact**: Zero. Momentum pulse uses zero Claude tokens, 1 Bybit API call/run, GitHub Actions free tier. Main scan token usage unchanged (~28k/run) — hot list is only used for Python pre-filtering, not sent to Claude.

### 2026-05-19 (v4) — Execution Fix: Breakeven Stops, Partial Profits & Realistic R:R Floor

**Problem**: After 98 evaluated trades, the data showed a clear pattern: Claude picks direction correctly 65% of the time (avg MFE 1.15R), but targets at 2.0-2.5R are unreachable for most trades. T1 hit rate was only 33%. Worse, trades where T1 was hit but price later reversed to stop were scored as full -1.0R losses — even though in real trading you'd move stop to breakeven after T1. The hard R:R >= 2:1 rule in the prompt was forcing Claude to set unrealistic targets, contradicting the strategic rules that said "set T1 at max 1.0R."

**3 Changes**:

**1. Breakeven Stop After T1 Hit** (`weekly_eval.py::evaluate_setup()`)
- Once T1 is hit during evaluation, the simulated stop moves from original stop_loss to entry price (breakeven)
- If price reverses to entry after T1 → exit reason `be_stop` at 0R, not `stop_loss` at -1.0R
- Example: DOGEUSDT (May 17) had MFE of 1.6R and T1 was hit, but reversed to stop → was -1.0R loss, now would be 0R breakeven
- New field `be_stop_hit` in eval results

**2. Partial Profit Model** (`weekly_eval.py`)
- New `blended_rr` field per trade: `0.5 * T1_rr + 0.5 * actual_rr` when T1 is hit, otherwise `actual_rr`
- Models realistic position management: take 50% profit at T1, trail remainder with BE stop
- New lifetime stats tracking: `blended_rr_sum`, `blended_wins/losses`, `be_stops`, `t1_then_t2/be/expire`
- Recent performance table now includes "Blended" column alongside raw Actual R:R
- Summary includes "Partial Profit Model" section with blended WR and avg R:R
- Strategic rules auto-generate "PARTIAL PROFIT HELPS" rule when blended WR exceeds raw WR by 5%+

**3. R:R Floor Lowered from 2:1 to 1.5:1** (`analyzer/prompts.py`)
- Data justification: avg MFE is 1.15R. Simulated T1 at 1.0R hits 62%, T1 at 0.75R hits 76% — vs 33% for current ~2.0R targets
- Expected value: T1 at 1.0R → EV +0.24R/trade. T1 at 0.75R → EV +0.33R/trade. Current → EV -0.06R/trade
- All prompt references updated: target placement, hard rules, validation checklist, ranking criteria, risk framework
- Still prefers 2:1+ when structure supports it, but 1.5:1 at a real structural level is now valid
- Position management section rewritten to emphasize "50% at T1 + BE stop" as default strategy

**CLAUDE.md updated**: R:R floor guardrail, evaluation system docs, glossary (blended R:R, BE stop).

**Lifetime stats reset**: `processed_run_tags` cleared to rebuild all stats from existing eval files with new fields. Old eval files show `n/a` for blended_rr (they were scored with old logic). Partial profit data will accumulate from next eval run forward.

**Expected impact**: The combination of realistic targets (1.5:1 floor) + partial profit scoring should show a meaningful improvement in blended win rate once new eval data comes in. The direction accuracy (65%) suggests the system has real edge that was being masked by unreachable targets.

### 2026-05-14 (v3) — Accuracy Overhaul: Prescriptive Rules, MFE-Based T1, Per-Symbol Tracking

**Problem**: The learning loop was identifying problems (targets too far, confidence miscalibrated, swing losing) but not telling Claude **what to do about them**. Rules were descriptive ("targets are optimistic") not prescriptive ("set T1 at max 1.0R from entry"). Several critical patterns were not flagged at all (high confidence underperformance, losing timeframes, losing directions, rank anomalies, symbol patterns).

**7 Improvements to the Strategic Rules Generator** (`weekly_eval.py::generate_strategic_rules()`):

1. **High confidence calibration check**: Detects when 'high' confidence underperforms 'medium' (currently 22% vs 43% WR) and instructs Claude to recalibrate what deserves 'high' label.

2. **Timeframe performance rules**: Flags underperforming timeframes (e.g., swing at 11% WR → "avoid swing setups"). Previously only tracked in stats, never surfaced as a rule.

3. **Direction performance rules**: Flags losing directions (e.g., shorts at 0/3 WR → "avoid short setups until data improves"). Prevents Claude from recommending proven losing patterns.

4. **Rank anomaly detection**: Detects when Rank #2 outperforms Rank #1 (53% vs 37%) and instructs Claude to re-evaluate ranking criteria — prioritize structural clarity over headline appeal.

5. **Per-symbol tracking**: New `by_symbol` bucket in `lifetime_stats.json`. Surfaces consistently winning symbols (priority boost) and losing symbols (require extra confluence). Tracks win rate per coin.

6. **MFE-based optimal T1 calculation**: Uses average MFE (1.34R) to compute a specific maximum T1 distance (0.75 × avg MFE = 1.0R). Claude sees the exact number, not just "targets too far."

7. **Simulated closer-T1 backtest**: `evaluate_setup()` now backtests what would happen if T1 were at 0.75R and 1.0R. Results aggregated in `lifetime_stats.json::simulated_t1` and included in strategic rules: "T1 at 0.75R would hit X% of trades vs current Y%."

**All rules now prescriptive**: Every rule includes an "ACTION:" line telling Claude exactly what to do, not just what's wrong. Example: old rule said "TARGETS OPTIMISTIC: gap is 2.2R". New rule says "TARGETS TOO FAR: avg MFE is 1.3R, so set T1 at max 1.0R from entry. Backtest shows T1 at 0.75R would hit 65% vs current 28.6%. ACTION: Place T1 at nearest real structural level, use 1.5-2× ATR."

**Terminal shortcut**: Added `quarterly-scan` alias to `~/.zshrc` (alongside existing `scan` and `eval-scan`).

**New eval JSON fields**: `sim_t1_075r_hit`, `sim_t1_100r_hit` — boolean flags per evaluated trade.

**New lifetime_stats fields**: `by_symbol` (per-symbol win/loss/R:R), `simulated_t1` (aggregate sim results).

**Token impact**: Strategic rules grow from ~500 to ~600-800 tokens due to more prescriptive rules. Justified by dramatically better specificity.

### 2026-05-03 (v2) — Tiered Knowledge Distillation: Scalable Evaluation Feedback

**Problem**: The evaluation feedback system sent all historical data to Claude every run via `summary.md` + `_derive_performance_rules()`. At 28 trades this was ~2K tokens, but it would grow to ~6K+ after a year (52 runs × 5 setups). The `_derive_performance_rules()` function re-read ALL eval JSON files on every nightly run — O(n) in the number of runs.

**Solution**: Replaced the monolithic approach with a 3-layer tiered knowledge distillation system.

**Layer 1: Lifetime Stats** (`lifetime_stats.json`) — New incremental running counters:
- Tracks wins/losses/R:R by: setup type, confidence, rank, model, timeframe, direction, monthly trend
- Also tracks: prediction gap (sum of predicted vs actual R:R), MFE stats, stop timing, target hit rates
- Updated O(1) per new eval — adds to running totals, never re-reads old eval files
- Uses `processed_run_tags` to know which evals are already counted (supports bootstrap + incremental)

**Layer 2: Strategic Rules** (`strategic_rules.md`, ~500 tokens → sent to Claude):
- Compact, durable rules derived algorithmically from Layer 1
- 7-15 numbered rules like: "MEDIUM CONFIDENCE BANNED: 0/14 wins", "TARGETS TOO FAR: gap of 2.7R"
- Only changes when statistics shift meaningfully — not every week
- Replaces the old `_derive_performance_rules()` which read every eval file

**Layer 3: Recent Performance** (`recent_performance.md`, ~800 tokens → sent to Claude):
- Rolling 4-week window of trade-by-trade outcomes
- Old trades fall off automatically — fixed size regardless of history
- Includes manual trade notes/lessons from the rolling window
- Replaces the "last 20 trades" table that was in summary.md

**Quarterly Deep Analysis** (`quarterly_analysis.py`) — New script:
- Uses Claude to find non-obvious patterns in evaluation data every ~3 months
- Feeds `lifetime_stats.json` + last 20 trades to Claude for qualitative analysis
- Looks for: temporal patterns, setup interaction effects, symbol patterns, sequence effects, direction bias
- Appends findings to `strategic_rules.md` under "Quarterly Deep Insights" section
- Keeps logs in `logs/performance/quarterly/`

**Prompt Size Comparison** (performance section):
| Timeframe | Old approach | New approach |
|---|---|---|
| Now (28 trades) | ~2K tokens | ~1,300 tokens |
| 6 months (130 trades) | ~4K+ tokens | ~1,300 tokens |
| 1 year (260 trades) | ~6K+ tokens | **~1,300 tokens** |

**Simplification of `prompts.py`**:
- Deleted `_derive_performance_rules()` — 170 lines of code that re-read all eval files
- `build_system_prompt()` now just reads 2 small files: `strategic_rules.md` + `recent_performance.md`
- File went from 195 to 60 lines

**What's preserved**:
- `summary.md` still generated as human-readable report (unchanged format)
- `win_rate_history.json` still maintained
- All existing eval JSONs untouched
- Full backward compatibility — first `update_lifetime_stats()` call bootstraps from existing evals

### 2026-05-03 — Feedback Loop Overhaul: Per-Trade Learning, MFE Tracking & Win Rate Trend

**Problem identified**: Claude received aggregate stats ("10.7% win rate") but never saw its specific trade failures. Token-saving changes had compressed all 28 evaluations into summaries, stripping the case-by-case data Claude needs to learn specific patterns. Claude also acknowledged mandatory rules in text but still violated them (e.g., including medium-confidence setups with R:R < 3:1).

**Per-Trade Prediction vs Reality Table** (`weekly_eval.py`)
- New "Your Predictions vs Reality" section in summary.md showing every individual evaluated trade
- Each row: date, symbol, direction, timeframe, confidence, TF confluence, predicted R:R, actual R:R, exit reason, MFE
- Claude now sees exactly which trades failed and by how much — not just aggregate stats
- Shows last 20 evaluated trades (compact table format, ~500 tokens)

**Max Favorable Excursion (MFE) Tracking** (`weekly_eval.py`)
- `evaluate_setup()` now tracks `max_favorable_rr` — how far price moved in Claude's predicted direction before the outcome
- Also tracks `candles_to_exit` — how quickly the stop was hit
- This is the critical diagnostic: if MFE is high but trades still lose → direction is right, stops too tight. If MFE is low → direction calls are wrong.
- Old evaluations show "n/a" (backward compatible). New evals will populate going forward.

**Prediction Accuracy Gap Metric**
- Computed and displayed: avg predicted R:R (2.0) vs avg actual R:R (-0.62) = **2.7R gap**
- Auto-generates mandatory rule when gap > 1.5R: "Your targets are SYSTEMATICALLY too optimistic"
- Direction accuracy diagnosis auto-generated once MFE data accumulates

**Entry Timing Analysis**
- Flags when >40% of stop-outs happen within 2 hours (8 candles on 15m) — indicates entries are too early

**Win Rate Trend Tracking**
- New `logs/performance/win_rate_history.json` — persistent snapshots of win rate after each eval run
- New "Win Rate Trend" table in summary.md — per-run win rate + cumulative win rate, chronologically
- Previous vs current comparison in overall stats: `**Win rate: 10.7%** (↓ -2.0% from previous eval) ⚠️ REGRESSION`
- Auto-alerts: flags "last 3 runs 0% win rate" or "win rate NOT improving"
- Mandatory rule derived from trend: if win rate not improving → "make BIGGER changes, not incremental tweaks"
- If win rate IS improving → "maintain current approach, don't loosen criteria"

**Pre-Inclusion Validation Checklist** (`prompts.py`)
- Added 6-point mandatory checklist Claude must run for EVERY setup before including it:
  1. Confidence + R:R pass performance rules
  2. TF confluence >= 3/4
  3. T1 within distance limits (scalp <1.5%, intraday <3%, swing <5%)
  4. Stop loss wide enough (scalp >=1%, intraday >=2%, swing >=3%)
  5. Not a chase (>5% move without pullback)
  6. Setup type has proven track record
- Failing any check → setup must be dropped to Risk Flags, not included

**Stronger Rule Enforcement** (`prompts.py`)
- Added explicit override clause: "MANDATORY Performance-Based Rules are NON-NEGOTIABLE. You must NOT include a setup that violates any mandatory rule, even if you think the setup looks good."
- Changed "Output 1 to 5 setups" → "Output 0 to 5 setups" with emphasis that 0 is valid

**Duplicate Elimination**
- Removed standalone trader notes section from `build_system_prompt()` — same data was already in summary.md's trade-by-trade section
- Saves ~300 tokens per run with no information loss

**Token Impact**: +700 tokens net (from ~19.3k to ~20k). Minimal cost increase for dramatically better learning signal.

### 2026-04-25 — Eval Bug Fix, Enriched Trade Journal & Token Cost Control

**Weekly Eval Bug Fix — Partial Evaluation Support**
- Fixed bug where a single "too early" setup would skip the entire run (swing setups blocked intraday setups from being evaluated)
- Changed from `break` (abort run) to `continue` (skip individual setup, evaluate the rest)
- Added partial eval tracking: runs with some setups still "too early" are re-queued on next eval run
- Merges new results into existing eval files — no duplicates, no missed setups
- Example: April 22 run has 3 intraday setups (2-day window) that were blocked by 2 swing setups (7-day window). Now the intraday ones get evaluated immediately, swing ones merge in later.

**Enriched Trade Journal Format**
- Each manual trade in `my_trades.json` now includes a `claude_recommendation` object linking back to Claude's original suggestion:
  - rank, model, setup_type, timeframe, confidence, tf_confluence
  - Full entry zone, SL, T1, T2, predicted R:R
- Added `failure_reason` tag per trade (e.g. `sl_too_tight`, `target_too_far`) for pattern aggregation
- Added `"open"` as a valid trade result (not counted in win/loss stats)
- Summary now shows:
  - **Recurring Failure Patterns** — aggregated failure categories so Claude sees what keeps going wrong
  - **Trade-by-Trade Analysis** — trader's actual execution side-by-side with Claude's recommendation, showing exactly where and why setups failed
  - Each trade entry: trader's execution, Claude's recommendation, lesson learned, failure category

**Token Cost Control for Feedback Loop**
- Capped trade-by-trade analysis in `summary.md` to last 10 trades (was unbounded)
- Capped trader notes injection in `prompts.py` to last 10 notes (was unbounded)
- Aggregate stats (win rate tables, failure patterns) remain uncapped — they summarize all history in fixed-size tables
- Without cap: 100 trades would add ~3,000–5,000 tokens per run. With cap: stays ~1,000–1,500 tokens regardless of history size
- Older trades still contribute to aggregate stats, just not shown individually to Claude

**New Trade Logged: ENJUSDT**
- Entry 0.06060, SL 0.0595 (from run 20260425_0751, Claude rank #3, haiku-4.5)
- Note: SL too tight — only 1.8% from entry, high risk of noise stop-out
- Tagged as `failure_reason: sl_too_tight`

### 2026-04-24 — Professional Trader Prompt & Trade Journal

**System Prompt Overhaul — Professional Trader Mindset**
- Rewrote Claude's identity from "disciplined analyst" to "professional crypto derivatives trader"
- Added 6 professional trading rules enforced in every analysis:
  - **Don't Chase**: rejects entries after >5% moves without pullback, respects overbought RSI
  - **BTC Correlation**: flags all alt longs as suspect when BTC drops >3%
  - **Liquidity & Trap Awareness**: warns about stop hunts at obvious levels, liquidity sweeps
  - **Realistic Targets**: Target 1 must be next actual S/R, not a dream level (learned from SPK trade)
  - **Position Management**: breakeven levels, partial TP guidance for every setup
  - **When to Skip**: extended moves, low-volume breakouts, crowded funding, news spikes
- Added "trap check" field to every setup output (what could go wrong)
- Added conflict resolution rules for disagreeing timeframes
- Market structure phase identification now mandatory (Accumulation/Markup/Distribution/Markdown)
- Token impact: ~800 tokens extra (~2300 vs ~1500), still within budget

**Manual Trade Journal**
- Created `logs/trades/my_trades.json` — user logs actual trades with entry, exit, result, and free-text notes
- Notes/lessons are injected directly into Claude's system prompt on every run
- First entry: SPKUSDT loss — "targets were too far, should have TP'd at 0.05255"

**Weekly Eval Improvements**
- Eval now only fetches klines for setups from last 7 weeks (prevents bloat after months of running)
- But always loads ALL past evaluation results for cumulative learning (summary uses full history)
- Three-phase design: (1) load all past evals, (2) evaluate new setups within 7-week window, (3) generate summary from everything
- Summary now includes "Trader's Actual Trades" section with manual log table
- Summary includes "Trader Notes & Lessons" section — fed back to Claude for self-improvement

### 2026-04-22 — Major Upgrade Session

**Multi-Timeframe Analysis**
- Added 4-timeframe scanning: 15m, 1h, 4h, 1D (was 1h only)
- Added EMA 20/50 trend detection per timeframe
- Claude checks multi-TF confluence for every recommendation (4/4=High, 3/4=Med, 2/4=Low)

**Knowledge-Based Python Pre-Filter**
- Broadened initial scan from 20 → 50 tickers (single API call)
- Hard disqualifiers: <$10M turnover or <$50M OI (from `02_risk_management`)
- Multi-factor scoring: liquidity, price action magnitude, funding extremes, OI+move combos, squeeze buildup, post-liquidation signals
- All thresholds derived from knowledge files, not arbitrary
- Pre-filter cuts 50 → 25 before any kline fetching (halves Bybit API calls)

**Always 5 Recommendations**
- Changed from 0-3 conservative setups to always 5 ranked opportunities
- Each with: multi-TF analysis, trade plan (entry/stop/target1/target2/R:R), confidence level
- Ranked by: R:R ratio, multi-TF confluence, volume confirmation, setup clarity

**Self-Evaluation Feedback Loop**
- Claude outputs structured JSON (`setups_json`) alongside readable brief
- `main.py` parses and archives to `logs/setups/` with model name
- `weekly_eval.py`: fetches actual 15m klines from Bybit, scores each setup
- Checks: entry triggered? → stop hit first or target? → actual R:R
- Aggregates stats by: setup type, confidence, rank, **model**
- Generates `logs/performance/summary.md` with actionable insights
- Claude reads performance summary on future runs → self-calibration

**Model Tracking**
- Every setup JSON records which Claude model generated it
- Weekly eval tracks win rate and avg R:R per model
- Enables future Sonnet vs Haiku comparison to find cost-effective option

**Telegram Delivery Improvements**
- Switched from Markdown to HTML parse mode (eliminates parse errors)
- Markdown→HTML converter handles `**bold**`, `*italic*`, `##` headers, `---` dividers
- Smart chunking: splits on section boundaries (`━━━` lines), not mid-sentence
- Retry with backoff on network errors (3 attempts: 2s, 4s, 6s delays)
- Fallback to plain text if HTML also fails
- 30s timeout per request

**Token Optimization**
- Removed 4 duplicate/unnecessary knowledge files (technical_analysis.md, watchlist.md, README.md, 00_recommended_reading.md)
- Compact JSON format (`separators=(',',':')`) — ~40% smaller market data
- Pre-filtering: Claude sees 25 pre-scored coins, not raw 50
- System prompt: ~16.7k tokens (down from ~20k+)
- Max output: 8000 tokens (5 setups + JSON block)

### 2026-04-21 — Initial Build

- Basic pipeline: Bybit → Claude (Haiku) → Telegram
- Single timeframe (1h), top 20 movers
- RSI(14), volume spike detection, 20-candle breakout
- 0-3 conservative setups, "no trade" valid output
- 8 knowledge files written (trading philosophy through glossary)
- Brief archiving to `logs/briefs/`

---

## What's Next (Backlog)

_Rewritten 2026-10-16 (alignment audit). The active roadmap + "resume here" pointer live in **"Current Status & Roadmap (READ FIRST)"** at the TOP of this file. Completed work is in the Changelog and is NOT repeated here. The items below are the only open ones; everything else from the old list was closed as done, superseded (pre-v13 metric or Claude-era) or without a consumer — see the last block._

**Running by themselves (nothing to do but read):**
- [x] **Daily trader book — paper trial 2026-10-19 → 11-01 DECIDED 2026-11-02: 42% / −0.23R → no real size; stays a paper lane** (user decision). Keep reading the Monday reviews (`logs/performance/weekly/review_<monday>.md`); a CUT the review flags is applied by one config line (`DAILY_DIRECTIONS` / `DAILY_DISABLED_SIGNALS`) only when the user says so (11-02: shorts flagged first by sample size, longs worse — left as is).
- [ ] **Forward test #1** (`range_reversion_short` 4h + vol gate, WATCH): decision at n=30 per the pre-registration; hard stops <60% after n=20 / expiry 2026-12-31. At n=3 and ~1.9/week it is projected to EXPIRE (n≈24) → the 4h mean-reversion family closes then. Read the monthly review; do not touch the rule.
- [ ] **Forward paper test #2** (XS momentum, Mondays, CI): decision at n=26 weeks ≈ **2027-04-12** (the old note said "2026-04-06" — a typo); kill rule MDD>25% at any n. If it PASSES: build the hardcoded risk engine (Phase B prerequisite) BEFORE any capital; user approval required.
- [ ] **Monthly review** (`logs/performance/monthly/`): facts written by the CI eval every 30 d (next ≈ 2026-11-15); run `eval-scan` on the Mac afterwards for the Codex pass; grade its open recommendations (`python monthly_review.py status`). This replaces the old recurring "check mechanical net vs +0.05R over 100 trades" item — the band and the pre-registered decision rules are the check now.

**Open research (each enters live only via `unified_backtest.py` + its own forward clock):**
- [ ] **Weekly NEW-INPUT cadence (since 2026-11-03)** — one data input the engine has never read per week, pre-registered, Test A (filter on the live rules) + Test B (4h signal), graded on the unseen half inside the week, composition check mandatory, confirmation only on untouched data. Ledger: `research/new_inputs_ledger.md`. Closed so far: order-book depth, fade-the-book, positioning, cross-venue funding/basis dispersion (all NO). Untried: Deribit options-implied data, stablecoin flows; on-chain reserves are paid. The 2024-10 → 2025-10 confirmation year is spent (read twice) — use an older window next.
- [ ] **Re-derive `mechanical_setups.EXPECTANCY` / `TEST_N` and the surface bar from the 2026-11-02 engine** (`unified_20261102.md`) — changes what is surfaced, so it is a user decision; until then the live surface bar still comes from the 2026-09-23 report.
- [x] **CLOSED 2026-10-16 — CVD on-venue (fork #4 Phase 2): FAIL under the pre-registered bar** (183 CVD-tagged trades, largest TEST confirm n = 11 < 15; `rsi_rejection_short` confirm not better than baseline on-venue). Collector cron removed, store kept in `logs/cvd/ci/`, Phase 5 closed. Banner + changelog have the numbers. Not coming back unless a better flow feed exists (Bybit has no free historical trade tape).
- [x] **R-2026-10-16-1 — NOT REPLICATED (2026-10-19).** Replicate `failed_breakout_short` on an untouched TEST period (≥60% / ≥30 / net>0). Run on the unified model, 30 symbols, entries 2026-09-24 → 10-19 (after the 2026-09-23 backtest's data): **51.1% / −0.067R (n = 45)**. Live shadow was 67.5% / +0.19R (n = 40) over the same weeks, in a market where the median coin fell 7.4%. Source: `scalp_study_20261019_trades.json` (B0 = today's trade). The next monthly review should grade the recommendation "refuted".
- [ ] **What comes after the 4h mean-reversion family** (needed by ~2026-12-31): candidates are product #2 (if its paper test holds) and whichever shadow rule clears 60% / 30 / net>0 on forward data (`head_to_head.md` promotion table; `facts_<date>.md` § 4–5). No new price-pattern hunting: the 2026-08-09 meta-conclusion still stands under v13 (forced daily picks are breakeven, 2026-10-16).
- [x] **Liquidation-cluster study with the corrected side — FAIL (2026-10-21).** Both the like-for-like harness re-run (1h NEAR TEST −0.075R vs ALL −0.101R) and the unified-engine version (NEAR TEST +0.100R vs ALL +0.161R; better on TRAIN only) fail the pre-registered bar → fork A closed for good. Changelog 2026-10-21.
- [ ] **`liq_fade_backtest.py` with the corrected side (found 2026-10-19).** It simulated both directions, so its "no edge" mostly stands, but the stop is anchored on the wrong extreme. Re-run on `logs/liquidations/ci/` before treating research item 1 as closed. Low prior, cheap.
- [ ] **Optional zero-cost cut**: rolling/anchored VWAP distance (turnover ÷ volume from Bybit klines) as ONE pre-registered filter in the unified harness — low prior; ranked below the items above.

**Infra / housekeeping:**
- [ ] Watch the `collector_health.yml` alerts; if the keeper misses closes, the fix is the `WG_CONF` endpoint (ProtonVPN free, NON-US), not a wider freshness window.
- [x] **Mac launchd scan DISABLED 2026-10-19** (user: everything on GitHub, laptop not needed; `launchctl unload -w`, plist kept). The 4 `momentum_pulse.yml` scan-retry crons remain as redundant CI backups of the scan keeper — trim them if the CI noise bothers you. The only Mac-only step left is the optional monthly Codex pass.
- [ ] If the liquidation store is ever needed again: `logs/liquidations/ci/` is the merged canonical copy (fork A closed; the CI artifacts expire from 2026-11-07).

**Closed 2026-10-16 by the alignment audit (not coming back unless a new hypothesis + unified test is written first):** lever #2 "raise per-trade R" (covered by the unified management sweep — net never clears zero out of sample); lever #3 "early-invalidation exit" (never re-tested on v13; a management idea only); Phase 5 ML meta-filter (its planned inputs — liq clusters, level map, CVD — are closed or unresolved; revisit only if the CVD test PASSES); Telegram signal-group reading, CoinGlass, "compress prompt tokens", quarterly Claude analysis (Claude-era, no consumer); long-blacklist review (the EXECUTE lane is empty); on-chain data (an idea without a hypothesis); a dashboard (the monthly facts/review cover it). Housekeeping done the same day: `quarterly-scan` alias removed (it called the Claude API), unused `BYBIT_API_KEY`/`BYBIT_API_SECRET` repo secrets deleted, the unloaded `com.user.liqcollector.plist` removed, all 197 CVD artifacts downloaded into `logs/cvd/ci/` before their 2026-11-15 expiry.

---

## Phase Status

**Currently: Phase A — analyst mode (signal-only).** The human makes every trading decision. The mechanical engine (pure Python) surfaces setups; no model is in the decision path (zero Claude calls; the only hosted-model role is the report-only monthly Codex review, 2026-10-16).

Phase B (auto-execution) will only be considered after:
1. The hit-rate bar is met on FORWARD data — ≥70% of surfaced suggestions profitable net of cost over ≥30 trades AND net expectancy > 0 (`HIT_RATE_TARGET_PCT` / `HIT_RATE_MIN_TRADES`; the monthly review's band reads GREEN) — or product #2's paper test PASSES at n=26 weeks.
2. A separate hard-coded risk engine (pure Python) for position sizing and stop enforcement.
3. Explicit user approval.

(The former "60+ days of evaluated data" and "Sonnet vs Haiku model comparison" preconditions are retired — the first is subsumed by the forward-trade floors above, the second is obsolete under the zero-Claude policy.)
