# Spec: "Deepvue-lite" — Personal Minervini Screener

**Status:** Draft v1 · 2026-07-11
**Companion to:** `stock-screener.md` (build milestones) — this spec re-themes those milestones around a concrete product goal.
**Next doc:** architecture & design (ask Claude after this spec is agreed).

---

## 1. What this is

A personal, self-hosted simulation of what Deepvue does for a Mark Minervini–style (SEPA) trader: a daily-updated database of US equities with computed ratings, plus a composable screening engine exposed via API. Core screening engine only — no charting UI in v1.

Two goals, in priority order:

1. **Interview artifact.** A Python research-pipeline project that survives grilling on numerical Python, data engineering, API design, testing, and cloud — mapped to gaps C2/C3/B5 in the skills-gap analysis.
2. **Actually usable.** Run it nightly, query "what passes the Trend Template today", maintain a watchlist.

## 2. Background: what Deepvue provides for SEPA

Minervini's SEPA workflow needs three things a raw data feed doesn't give you:

- **Stage analysis via the Trend Template** — a mechanical 8-criteria filter that finds Stage 2 uptrends (the only stage he buys).
- **Relative Strength (RS) Rating** — a percentile rank (1–99) of each stock's price performance vs the whole universe, IBD-style. Deepvue computes this natively and requires RS ≥ 70 in its Minervini screens.
- **Composable screens** — filter groups with AND/OR logic over precomputed metrics, so "Trend Template AND avg volume > 500k AND price > $10" is a config, not code.

Deepvue also does EPS/Composite ratings, VCP detection, charts, alerts, sector rotation. **Out of scope for v1** (see §6).

## 3. Functional requirements

### F1. Universe & data ingestion
- Daily OHLCV for a defined universe: Russell 1000-ish (~1,000 liquid US common stocks) + SPY as benchmark. Source: yfinance (free); adapter layer so the source is swappable later.
- Split/dividend-adjusted prices; handle missing days, delistings, weird tickers without crashing the run.
- Stored as Parquet, partitioned by date. Re-runs idempotent.
- Data-quality checks as code: row counts vs expected, NaN thresholds, price-jump sanity check; a failed check fails the run loudly.

### F2. RS Rating engine
- IBD-style approximation: weighted 12-month return per stock —
  `RS_raw = 0.4·ret(63d) + 0.2·ret(126d) + 0.2·ret(189d) + 0.2·ret(252d)` (trading days),
  then percentile-rank across the universe → integer 1–99.
- Computed vectorized (no per-ticker Python loops); recomputed nightly; historical RS retained so screens can be run "as of" a past date.

### F3. Trend Template screen (the flagship)
All 8 Minervini criteria, each a named, individually-testable predicate:

1. Price > 150-day SMA and > 200-day SMA
2. 150-day SMA > 200-day SMA
3. 200-day SMA trending up for ≥ 1 month (~21 trading days)
4. 50-day SMA > 150-day SMA and > 200-day SMA
5. Price > 50-day SMA
6. Price ≥ 30% above 52-week low
7. Price within 25% of 52-week high
8. RS Rating ≥ 70

Output: pass/fail per criterion per stock (not just the final boolean — "fails only #7" is useful to a trader and demonstrates design thinking).

### F4. Composable screening engine
- Screens defined declaratively (YAML/JSON or pydantic models): metric, operator, threshold, AND/OR groups.
- Trend Template ships as a built-in screen definition, not hard-coded logic — proves the engine is general.
- Supplementary metrics available as filters: avg dollar volume, price floor, volume z-score, % off high, 20d volatility.

### F5. API (FastAPI)
- `POST /screen` — run a screen definition, return matches with per-criterion detail.
- `GET /screens` — list saved screens; `GET /signals/{ticker}` — metric history for one ticker.
- `GET /watchlist`, `POST /watchlist/{ticker}` — simple persistence (SQLite is fine).
- Pydantic validation everywhere; OpenAPI docs for free.
- Signal results cached; cache keyed on data version (latest ingest date) so staleness is detectable, not guessed.

### F6. Operations
- Nightly scheduled ingest + recompute (cron/ECS scheduled task).
- Prometheus metrics: ingest freshness, universe coverage %, API latency; alert if data is stale > 1 trading day.

### F7 (stretch). VCP heuristic + mini backtest
- VCP: detect successive contractions (each pullback shallower than the last) with a simple rolling high/low algorithm — label as *heuristic*, Deepvue's is proprietary.
- Backtest: monthly-rebalanced equal-weight portfolio of Trend Template passers vs SPY; report returns/Sharpe/max drawdown **and the three ways the backtest lies** (survivorship bias in universe, no transaction costs, no slippage/fills).

## 4. Non-functional requirements

- Nightly full recompute for 1,000 tickers × 2 years of history completes in < 5 minutes on a laptop (forces vectorization).
- Fully reproducible: `pyproject.toml`, pinned deps, one command to rebuild the dataset from scratch.
- CI on every push: ruff + pytest. Signal math tested against hand-computed golden values.
- No lookahead bias: every rolling metric used in a screen is computed from data available at the close being screened (`shift` discipline — an explicit test asserts this).

## 5. Data model (v1)

- `prices` — Parquet, partitioned by date: ticker, OHLCV, adjusted close.
- `metrics` — Parquet, partitioned by date: ticker, SMAs (50/150/200), 52wk high/low, RS raw + rating, volume stats, per-criterion trend-template booleans.
- `screens` — YAML/JSON definitions in repo.
- `watchlist` — SQLite table.

## 6. Non-goals (v1)

Charting UI, intraday data, EPS/fundamental ratings (yfinance fundamentals are unreliable), alerts/notifications, sector rotation dashboards, multi-user anything, real VCP replication. Each is a deliberate cut you can defend in an interview: "I scoped to the screening engine because that's where the data-engineering and numerical-Python depth is."

## 7. Mapping to the existing 33-hr milestone plan

| stock-screener.md milestone | Re-themed as |
|---|---|
| M1 Ingestion & Parquet (5h) | F1 — universe becomes Russell-1000-ish + SPY |
| M2 Vectorized signals (6h) | F2 + F3 metrics — RS rating and the 8 criteria replace generic RSI/momentum; keep the loop-vs-vectorized benchmark |
| M3 Screening engine + API (6h) | F4 + F5 — Trend Template as the built-in demo screen |
| M4 Tests + CI (4h) | §4 — golden-value tests for RS math and each criterion; lookahead-bias test |
| M5 Cloud + monitoring (6h) | F6 — freshness alert is the star |
| M6 Backtest (6h, stretch) | F7 |

All explain-it checkpoints in `stock-screener.md` still apply unchanged.

## 8. Python concepts you'll hit (interview coverage)

- **M1:** context managers, exceptions/retries, pathlib, pyarrow dtypes, idempotency
- **M2:** NumPy broadcasting, pandas groupby/rolling/rank, views vs copies, NaN policy, vectorization vs interpreter overhead
- **M3:** pydantic/typing, decorators (caching), async basics in FastAPI, module/package design
- **M4:** pytest fixtures & parametrize, float tolerances, property-style tests
- **M5:** packaging, Docker, env/config handling
- Throughout: generators for chunked ingest, dataclasses vs pydantic, `functools`, logging

## 9. Open questions (answer before architecture doc)

1. Universe source: hardcoded ticker list in repo (simple, survivorship-biased — acknowledge it) vs scraped index constituents? **Recommend: static list + a README note on the bias.**
2. History depth: 2 years (enough for 252d RS + 200d SMA warmup) vs 5 years (better backtest)? **Recommend: 2y to start.**
3. Watchlist in v1 or defer? **Recommend: defer to after M3 — it's CRUD, low interview value.**

**Next step:** agree/edit this spec → ask for the architecture diagram + component design doc.

---

## 10. Deepvue trial month — how to spend it

Deepvue = your **requirements oracle + validation benchmark**, not something to imitate feature-by-feature. Four phases, aligned to the build schedule (screener = weeks 3–4 of the 4-week plan):

### Phase 0 — Capture golden screens (NOW, before building · 2–3 hrs, one sitting)
1. Recreate your screenshot's screen in Deepvue (mkt cap > $5B, avg $ vol > $50M, common stock only, last > $15, price > 50d & 200d SMA, pre-mkt % — note which parts v1 can't replicate).
2. Save the 2–3 screens you'd *actually trade with* (include Deepvue's Minervini Trend Template).
3. **Record results on fixed dates:** for each screen, copy the passing ticker list + a few metric values into `tests/golden/deepvue_YYYY-MM-DD.md`. These become acceptance tests — spec by example.
4. Skim the full filter catalog ONCE and log which of the ~900 filters you'd genuinely use → that list is the v2 backlog ceiling. (Feature discipline: Deepvue has 900 filters; you need ~12.)

### Phase 1 — Build weeks (use Deepvue lightly · 10 min/day)
Build M1–M3 per §7. Use Deepvue as a *user* each morning (pre-market or after close). Keep a **gap log** in this file: "Deepvue does X → need it? now / v2 / never". Don't act on the log mid-build — scope creep kills the 33-hr budget.

### Phase 2 — Validation (build week 2, after M3 works)
Run your saved screens in BOTH systems on the same date. Diff the ticker lists. **Every discrepancy is the curriculum:** adjusted vs unadjusted prices, universe membership differences, your RS approximation vs their proprietary rating, criterion boundary cases (≥ vs >). Write findings into README as "Benchmarking against a commercial screener" — this section is worth more in interviews than any feature.

### Phase 3 — Trial end
Final audit of the gap log → prioritize v2 backlog (≤5 items). Decide renew/cancel on trading value alone; the engineering value has been extracted.

### Screenshot-filter alignment map

| Deepvue filter (your screenshot) | v1 status |
|---|---|
| Market Cap > $5B | **ADD to F4 metrics** — yfinance shares outstanding × price; cheap |
| Avg $ Vol 20d > $50M | ✅ F4 (avg dollar volume) |
| ETF/ETN: No, Common Stock only | ✅ F1 universe definition (curated list already excludes) |
| Last > $15 | ✅ F4 price floor |
| Price vs 50d/200d SMA > 0% | ✅ F3 criteria 1 & 5 |
| Price vs 10d/21d SMA | **ADD** — trivial once SMA machinery exists |
| Pre/Post Market % Change | ❌ extended-hours data isn't free — substitute **gap-at-open** (open vs prior close) and say why; honest limitation for the README |
