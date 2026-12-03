# HANDOVER — crypto-screener (state as of 2026-12-03)

You are taking over a personal research and paper-trading project for Bybit USDT perpetual futures.
This file is your entry point. Read it fully, then read the files in "Read next", in that order.
Everything here was verified against the repo on 2026-12-03; anything newer lives in the files it points to.

Repo: `https://github.com/RenaldoLouis/Telegram_crypto` (PUBLIC — never commit secrets), branch `master`.

---

## 1. What this project is, in five lines

1. A pure-Python engine scans ~30 Bybit perps at every 4h candle close, builds trade setups from a fixed set of rules, and sends a Telegram brief (BTC-first market context + up to 3 "daily picks").
2. Every setup is scored later against real 15m price data with one shared trade simulator (`trade_sim.py`), net of fees, slippage and funding.
3. Around it run several **pre-registered forward paper tests** (portfolio books, not per-trade) and a weekly "new data input" research cadence.
4. **No order is ever placed.** Bybit is read through public endpoints only (no API key). The human trades manually, if at all.
5. Everything runs on **GitHub Actions**. No laptop or server is needed for the live system. The only step that does not run on GitHub is the monthly Codex review pass, which you now run on your server (see §5).

## 2. The goal (north star) and the yardstick

**Goal:** a proven, owned, fully mechanical trading edge that one day trades itself.
Phase A (now) = analyst only, prove the edge. Phase B (auto-execution) is allowed ONLY after (a) the edge is proven on forward data, (b) a separate hard-coded Python risk engine exists, and (c) the owner explicitly approves. None of the three is met.

**Yardstick (owner decision 2026-10-21, replaces the old ≥70% hit-rate bar for new work):**
net R per trade > 0 after costs · net profit factor ≥ 1.3 · ≥ 55% of weeks green · in backtests, beats random entries with the same management by ≥ 0.05R.
Win rate and drawdown are reported, not gated. Pre-registered tests that already run keep their own bars (listed in §5).

**Honest status: no edge is proven.** Six months of work produced many clean NO results and three forward paper tests that are still running.

## 3. Hard rules — do not break these

1. **No write-path Bybit calls** (place/cancel order, etc.). No Bybit API key. No auto-execution.
2. **No hosted LLM in the decision path.** Direction, entry, stop, targets, selection are always deterministic Python. Zero Claude API calls since 2026-09-10. This applies to you too: you may write and run code and studies, but a trade decision must never come from your own judgement at runtime. The single permitted hosted-model role is the monthly report-only review (`monthly_review.py ai`), which cannot change a rule.
3. **One trade model everywhere.** Signals on CLOSED bars only (`signal_rules.detect_at`), entry per `config.ENTRY_MODEL` (`limit_open`: post-only limit at the next 15m open, 30-min wait, maker fee), simulated by `trade_sim`. Any new rule, filter or management change is validated in `unified_backtest.py` and nowhere else. A rule that exists only live or only in a backtest is a bug.
4. **Pre-register before results.** For any study: commit `logs/backtest_reports/prereg_<topic>_<date>.md` (hypothesis, data, variants, bar) BEFORE computing features or results; then commit the code + tests ("before results"); then the run + verdict. Fit half selects, unseen half grades. Count every variant tried (multiple testing).
5. **Never tune a running forward test.** Paper tests are frozen by `rules_hash` / code fingerprints (`FROZEN_CODE`). Editing a fingerprinted function makes the run refuse — that is a new test with a new clock, which needs owner approval.
6. **The system never changes its own rules.** Reviews recommend; a cut or promotion is one config line made by a human-approved commit.
7. **Do not weaken the R:R structure:** T1 is a partial at 0.75–1.0R, T2 must be ≥ 1.5R (`main.setup_violations`).
8. **Honesty over hope.** Report negative results plainly. A proven "no edge" is a valid answer. Check every apparent lead for **direction mix** (see §8): most leads so far were just "shorts in a falling market".
9. Python native types before `json.dumps` (numpy bools/floats break it).
10. Commit messages explain what and why; push with `git pull --rebase` + retry (CI pushes to `master` many times a day).

## 4. How the live system runs (all GitHub Actions)

| Workflow | What it does | Cadence |
|---|---|---|
| `scan_keeper.yml` | **Primary.** Long-lived job (~5.5 h, chains itself): sleeps to each 4h close, runs `main.py` at +2 min (retries +15/+30/+50), VPN health-checked. Writes `logs/scan_keeper/coverage.jsonl`. After the 00:00 UTC close: `weekly_eval.py` (daily scoring); Mondays: `weekly_review.py` + dispatches the paper tests. Runs `liquidation_collector.py` and `options_collector.py` in the background. Hourly watchdog restarts the chain if dead. | every 4h close |
| `momentum_pulse.yml` | Momentum pulse (hot list + market regime) + backup scan retries | every 2h |
| `xs_momentum_paper.yml` | Paper test #2 (rebalance + score) | Mondays |
| `blend_paper.yml` | Paper test #3 + the paper tournament (second step) | daily |
| `collector_health.yml` | Telegram alert if any 4h close in 24 h lacks an `ok:true` coverage line or a workflow drops below its success threshold | daily 06:45 UTC |
| `liquidation_collector.yml`, `cvd_collector.yml` | Manual-only now (stopped) | — |

**Coverage check (2026-12-03):** last 14 days 85/85 closes scanned OK.

**Network:** Bybit is reached through a split-tunnel WireGuard VPN (`.github/actions/bybit-vpn`, secret `WG_CONF`, ProtonVPN free, Japan server). Bybit rejects US IPs; Indonesian ISPs block Bybit and Telegram. If scans start failing on timeouts, rotate `WG_CONF` to a fresh NON-US ProtonVPN WireGuard config (platform "Router"): `base64 -i file.conf | tr -d '\n' | gh secret set WG_CONF`.

**GitHub secrets in use:** `WG_CONF`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (CI has no Anthropic key on purpose). Get the values from the owner; never print or commit them.

**If you run things on your server:** Python 3.14 venv (`python -m venv venv && source venv/bin/activate && pip install -r requirements.txt`), `.env` with `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (Telethon keys optional, reader disabled). Your server's IP must not be US-located and must reach `api.bybit.com` / `api.bytick.com`; test with one public ticker call before anything else. **Do not run `main.py` on a schedule from the server** — the scan keeper already does it and a second scanner sends duplicate briefs and duplicate setups. Run studies, tests and manual checks only.

## 5. Running tests and their clocks (as of 2026-12-03)

| Test | What | Bar (pre-registered) | Now | Next date |
|---|---|---|---|---|
| **Forward test #1** | `range_reversion_short` 4h + `vol_spike ≥ 1.5`, frozen, per trade | n = 30: ≥ 70% + net > 0 → EXECUTE small; 60–70% → extend to 50; < 60% → retire. **Hard expiry: n < 30 by 2026-12-31 → the 4h mean-reversion family is closed** | n = 6 on 2026-11-16 (5/6 green, +0.37R); pace ≈ 1/week → will NOT reach 30 | **2026-12-31: apply the expiry rule (close the family) and write it up** |
| **Paper #2** — weekly cross-sectional momentum L/S (k = 56, k = 91) | `xs_momentum_paper.py`, crypto-only, 10% cap, fees + funding | n = 26 weeks: Sharpe ≥ 1.0, MDD ≤ 20%, ≥ 55% weeks + → PASS; Sharpe < 0.5 → FAIL; MDD > 25% → KILLED | 8/26 weeks. k56 +18.7%, Sharpe 2.53, MDD 10.8%; k91 +14.5%, Sharpe 2.17, MDD 9.1%. The only line that ever cleared a pre-registered backtest bar — but that backtest was a 2025-26 result (flat 2021-24) | n = 26 ≈ early April 2027 |
| **Paper #3** — frozen 4-sleeve blend at 10% vol | `blend_paper.py` | KILL: DD > 15% or 4 red months in a row. After Nov 2026–Apr 2027: PASS = net > 0, ≥ 4/6 months green, Sharpe ≥ 0.75, DD ≤ 12.5% | 1/6 months; +1.84% since 10-25, Nov −0.05% (red), DD 2.8% | monthly; decision after April 2027 |
| **Paper tournament** | 4 blend sleeves alone + 3 random controls, `tournament_paper.py` | Stage 1 (11-02 → 2027-01-31): DD > 15% out; ≤ 2 picks with net > 0 and Sharpe above every control. Stage 2 (2027-02-01 → 08-01): one-sided t-test, Holm 5% | week 5/13. 28-day momentum +6.6%; funding carry −4.1%; new-listing short −1.1%; BTC trend 0%; controls −3.4…−6.9% | **2027-02-01 selection** (written once to `logs/tournament/selection.json`) |
| **Daily trader book** | ≤ 3 picks/day from gated candidates | judged weekly by the owner; cut rule: ≥ 20 scored with net < 0 → CUT | Paper only (owner: no real money, 2026-11-02). **Longs cut 2026-11-17** (`DAILY_DIRECTIONS = ("short",)`). Trial since 10-19: 105 scored, 56%, +0.01R; shorts 69 scored 65% / +0.18R; longs 36 scored 39% / −0.33R | every Monday |
| **Checklist ≥ 5 forward log** | 9-point trader's checklist stamped on every candidate (`checklist.py`), changes no pick | at 30 scored with net > 0 and above all → owner decides whether picks rank by score | Review says READY (58 scored, +0.15R vs all +0.06R) — **but see §8: the lift is direction mix, not skill** | owner decision |
| **Options skew recorder** | Deribit 25d risk reversal / butterfly / ATM IV / put-call, BTC + ETH, every 15 min → `logs/market/options/` | data only | Filling (≈ 1,480 rows per coin since 2026-11-17) | testable as a new input ~mid/late December |

Monthly review: `weekly_eval.py` writes `logs/performance/monthly/facts_<date>.{json,md}` every 30 days (last 2026-11-16, next ≈ 2026-12-16). **The Codex pass is now your job** (Codex CLI is installed on your server): when a new facts file appears (`git pull --rebase` first), run `python monthly_review.py ai`. It calls `codex exec -s read-only` (model `gpt-6.1-sol`, medium effort), writes `review_<date>.md`, then Python checks every figure against the facts file and records the recommendations in `recommendations.jsonl`. Commit and push `logs/performance/monthly/` afterwards. Use `--dry-run` to see the prompt. If the model name is not available on your Codex install, tell the owner instead of silently switching models. The review is report-only: it never changes a rule, and if it fails the facts file stands on its own.

## 6. What was tried and FAILED (do not re-propose without a genuinely new hypothesis)

All pre-registered, all on the unified engine unless noted. Details: `progress.md` changelog, `research/new_inputs_ledger.md`, `logs/backtest_reports/`.

- **Price-pattern rules as a book:** best-rule-per-day 54.5% / −0.11R on TEST; daily-book policy replayed on 6 months: −0.087R, 5/6 months red.
- **Win rate at 1:1** (`win_rate_geometry.py`): hit rate is set by target/stop geometry; our entries = random entries at every target size. 80% at 1:1 would need a +0.6R edge.
- **15m scalping** 1:1 / 1:1.5 → below a no-skill baseline. 12h hold cap / CPI-NFP-FOMC blackout → no effect.
- **Single-coin trend following** (daily breakout + ATR trail) → random entries with the same exit do as well.
- **Top-down multi-TF entry** (4h + 1h agreement, 15m trigger) → halves disagree, NO. **Cascade** 4h → 1h → 30m sweep → 15m → NO in all 4 periods; 2× stop version confirmed on 2024-25 → NO. Family closed.
- **Indicators as filters/rules:** MA200, Bollinger stretch/fade/squeeze, A/D, OBV → nothing profitable on TEST.
- **Let winners run** (ATR trail / 3R bracket on checklist ≥ 5) → regime-dependent, PF < 1.3.
- **Daily L/S books** (basis_24h, BTC catch-up lead-lag) → NO.
- **11 classic daily-trader strategies** (`playbook_study.py`) → all NO, even before fees.
- **Edge search** across all 826 Bybit perps incl. delisted, 114 variants, locked holdout → 0 finalists; waived best blend FAILED the holdout on drawdown by 0.6 pt. **The 2025-01 → 2026-10 holdout is SPENT.**
- **Liquidation clusters (fork A)** → FAIL, closed for good (old studies had the side backwards — see §8).
- **CVD / order-flow slope (fork #4)** → FAIL on-venue; collector stopped.
- **Regime label** → not informative for 7-day forward returns (kept only as a risk cap).
- **Funding carry as its own hedged product** → dead (Sharpe −0.64, MDD 78%).
- **`failed_breakout_short` 6-week "PROMOTABLE" record** → did not survive 12 months with live selection rebuilt (−0.015R, n 1,253).
- **Weekly new-input cadence (weeks 1–3b):** order-book depth, fade-the-book, Binance crowd/top-trader positioning, cross-venue funding/basis dispersion, Deribit DVOL, stablecoin supply → all NO.
- **Data sources assessed and skipped:** Massive.com/Polygon (spot only), Orion Terminal (Cloudflare + ToS; its columns are rebuilt from Bybit in `checklist.py`).

## 7. What worked (infrastructure and method, not edge)

- v13 unified measurement chain: backtest == evaluator (`engine_parity.py` gap +0.077 → +0.025R; the rest = late scans).
- Scan keeper on GitHub: 100% close coverage recently; laptop out of the critical path.
- Pre-registration protocol with fit/unseen halves, random controls and composition checks.
- Paper test #2 (momentum book) — the only thing that cleared a pre-registered bar, and leading the forward table so far.
- Crypto-only universe filter (`config.SCAN_EXCLUDE_SYMBOL_TYPES`), OI pre-filter in USD (`openInterestValue`).

## 8. Lessons that cost real time (read before any analysis)

1. **Direction mix fakes edges.** BTC fell ~6 weeks in a row into mid-November; every "lead" (WATCH PROMOTABLE shorts, checklist READY, fade-the-book) was mostly "shorts in a falling market". v2 shorts +0.23R/bet vs longs −0.25R = mirror image. Same rules on history: `trend_pullback_short` +0.027R (2024-25) and −0.077R (2026-05→11). **Always split by direction and compare against random entries of the same direction before believing a lift.** The promotion readout in `head_to_head.md` still has no market-direction control (open item).
2. **Liquidation side:** in Bybit's allLiquidation stream `S="Buy"` means a LONG was liquidated (position side).
3. **Refresh the kline cache before harness runs** (`logs/backtest_cache/`, cache-first, no expiry).
4. **Always apply the registered population** (e.g. the 29-symbol filter); the DVOL study's first run forgot it.
5. **Untouched data is a finite resource.** The 2024-10 → 2025-10 trade year has been read three times; the next confirmation needs an older window (e.g. 2023-10 → 2024-10).
6. **A market-wide number (DVOL, stablecoins, regime) gives every coin the same reading** → only a few dozen independent observations per year; fit-half lifts are usually one or two regimes.
7. **Short forward samples lie.** A no-edge book passes a 6-month practical bar ~23% of the time; one of ten such books ~93%. That is why the tournament has random controls and a second stage.
8. **Late scans cost ≈ −0.07R each** — keep the keeper on time.
9. **Pre-v13 numbers (before 2026-09-23) are non-comparable.** Pre-11-02 unified-backtest numbers are 0.02–0.08R optimistic. `mechanical_setups.EXPECTANCY` / `TEST_N` and the surface bar were NOT re-derived after the 11-02 parity fix (owner decision open).

## 9. Open items and owner decisions pending

1. **2026-12-31 — forward test #1 hard expiry.** Projected n ≈ 12 < 30 → by its own rule the 4h mean-reversion family closes. Write it up in `progress.md`; do not extend without the owner.
2. **Checklist READY** — the weekly review asks whether picks should rank by checklist score. The analysis says no (direction mix). Present that to the owner; do not switch it yourself.
3. **Market-direction control for the promotion readout** (random same-direction entries) — offered, not built. Highest-value small fix.
4. **Re-derive `EXPECTANCY` / `TEST_N`** after the 11-02 parity fix — owner decision open.
5. **Next new input:** options skew / put-call (recorded since 11-17) once ~4–6 weeks exist (~mid/late December). Other untried candidates: stablecoin exchange balances, on-chain flows (paid), Binance taker ratio (low prior). See `research/new_inputs_ledger.md`.
6. **2027-02-01** tournament stage-1 selection; **~April 2027** paper #2 decision and paper #3 six-month verdict.
7. Carry (cash-and-carry funding/basis) is shown in the Monday review as description only; a manual "consistency sleeve" was offered, never decided.

## 10. How the owner wants you to work

- **Language:** English, plain and short. Facts and numbers, no hype, no unproven superlatives.
- **Cadence:** the owner thinks like a trader: daily trades, weekly reviews. They reject month-scale answers. For any proposal state **how many weeks until the first read**.
- **Ask before:** changing a live rule or config line, starting/stopping a paper test, rotating secrets, anything that sends money or orders (never), anything outward-facing.
- **Do on your own:** read-only checks, studies under the pre-registration protocol, offline tests, docs, bug fixes with a reproduction first (reproduce → evidence → smallest fix → re-run → regression test).
- Update `progress.md` (changelog at top of "Changelog") and the relevant `CLAUDE.md` UPDATE paragraph after each unit of work; add a row to `research/new_inputs_ledger.md` for each new input.
- Run the relevant `test_*.py` after every change and report the real output.

## 11. Daily / weekly routine for you

- **Daily:** check `logs/scan_keeper/coverage.jsonl` (every 4h close has `ok:true`), `gh run list --workflow=scan_keeper.yml --limit 10`, and `blend_paper.yml`. On failures: VPN first (rotate `WG_CONF`), then Bybit status.
- **Monday:** read `logs/performance/weekly/review_<monday>.md`, `logs/tournament/table.md`, `logs/xs_momentum/scorecard.md`, `logs/blend_paper/scorecard.md`; summarise to the owner in a few lines, including direction split.
- **Monthly (next ≈ 2026-12-16):** when a new `logs/performance/monthly/facts_<date>.md` lands, run `python monthly_review.py ai`, read the review, push it, and send the owner a short summary.

## 12. Read next (in this order)

1. `CLAUDE.md` — the full project manual: north star, dated UPDATE paragraphs (2026-09-23 → 2026-11-05), architecture tree, commands, glossary. Long; read the goal, discipline and architecture sections fully, skim the glossary.
2. `progress.md` § "Current Status & Roadmap" and the newest "Changelog" entries (2026-11-17 back to 2026-10-19).
3. `research/new_inputs_ledger.md` — every weekly input, verdict, store, and the untried list.
4. `research/edge_sources_20261019.md` — literature: why TA fails after costs, where evidence for edge lives.
5. The pre-registrations of the running tests: `logs/backtest_reports/prereg_blend_paper_20261025.md`, `prereg_tournament_20261026.md`, and the "PRE-REGISTERED FORWARD TEST" banners in `progress.md`.
6. `config.py`, `main.py`, `signal_rules.py`, `trade_sim.py`, `unified_backtest.py`, `weekly_eval.py` — the core code path.

## 13. Key commands

```bash
source venv/bin/activate
python unified_backtest.py --max-symbols 30 --days 180   # the ONLY validation path
python engine_parity.py                                  # after any engine/evaluator change
python weekly_eval.py                                    # score setups (CI does this daily)
python weekly_review.py --no-telegram                    # last completed week
python monthly_review.py status                          # tests, band, open recommendations
python xs_momentum_paper.py score | blend_paper.py status | tournament_paper.py status
for t in test_*.py; do python "$t" || echo "FAIL $t"; done   # offline tests
gh run list --workflow=scan_keeper.yml --limit 10
```

Gitignored stores (not in the clone; rebuild with their `*_data.py fetch` commands if needed): `logs/backtest_cache/` (klines, order book 665 MB, positioning, venues, DVOL, stablecoins, edge), `logs/liquidations/`, `logs/cvd/`.
