# Project 2: Stock Screener → Mini Research Pipeline — Learning-Partner Build Guide

**Reposition it.** A React CRUD screener impresses nobody at Cubist/QRT. Rebuild it as a **Python research pipeline with a screening API** — it then covers your three weakest interview areas at once: numerical Python (C3), cloud (C2), and research-infra thinking (B5). Keep React only as an optional thin UI.

**Repo shape:**
```
screener/
├── pyproject.toml
├── src/screener/
│   ├── ingest.py      # data download + storage
│   ├── signals.py     # vectorized computations
│   ├── screen.py      # filtering engine
│   └── api.py         # FastAPI
├── tests/
├── .github/workflows/ci.yml
└── README.md
```

---

## Milestone 1 — Data ingestion & storage (5 hrs)
**Build:** download daily OHLCV for ~500 tickers (yfinance), store as **Parquet partitioned by date**; handle missing data, splits, weird tickers; idempotent re-runs.

**Learn:** columnar storage (why Parquet beats CSV: column pruning, compression, dtypes), point-in-time discipline, data-quality checks as code.

**Explain-it checkpoints:**
- Why Parquet? What's predicate pushdown?
- What data-quality checks run on ingest, and what happens when one fails?
- How is a re-run idempotent?

## Milestone 2 — Vectorized signals (6 hrs)
**Build:** in pandas/NumPy, no Python loops: returns, 20d rolling volatility, SMA/EMA crossovers, RSI, 12-1 momentum, volume z-score. Benchmark one signal loop-based vs vectorized; put the numbers in the README.

**Learn:** broadcasting, `groupby`/`rolling`/`resample`, views vs copies, NaN policy at series starts.

**Explain-it checkpoints:**
- Why is the vectorized version ~100x faster? (interpreter overhead vs C loops, contiguous memory)
- How do you avoid lookahead bias in a rolling signal? (`shift(1)` — where and why)
- Rolling vol per symbol on a multi-symbol frame — narrate the groupby.

## Milestone 3 — Screening engine + API (6 hrs)
**Build:** composable filter engine ("vol < X AND momentum > Y", declarative config), FastAPI endpoints (`/screen`, `/signals/{ticker}`), pydantic validation, caching of computed signals.

**Learn:** API design, FastAPI vs your Flask experience (typing, async, autodocs), cache invalidation policy.

**Explain-it checkpoints:**
- How does a new signal get added — what files change? (framework thinking → QRT track)
- Cache staleness: how do you know when to recompute?

## Milestone 4 — Tests + CI (4 hrs)
**Build:** pytest with fixtures + parametrize (signal math against hand-computed values, API tests via TestClient), GitHub Actions: lint (ruff) + tests on push.

**Learn:** testing numerical code (tolerances, golden values), CI beyond Jenkins.

**Explain-it checkpoint:**
- How do you test a rolling volatility function is *correct*, not just running?

## Milestone 5 — Cloud deploy + monitoring (6 hrs)
**Build:** Dockerize; deploy to AWS (ECS or plain EC2, free tier); data in S3; nightly ingest via scheduled task; add Prometheus metrics + a Grafana dashboard (request latency, ingest freshness, signal staleness alert).

**Learn:** IAM roles, S3 beyond blob-dumping, EC2/ECS basics — this converts "cloud: S3 only" into a real JD checkbox. Monitoring *data freshness* mirrors Cubist's "live analytics processes."

**Explain-it checkpoints:**
- What IAM permissions does the service have and why no more?
- Your ingest silently produced garbage — which alert catches it?

## Milestone 6 (stretch) — Tiny backtester (6 hrs)
**Build:** given a screen, form an equal-weight portfolio, rebalance monthly, compute returns/Sharpe/max drawdown vs SPY.

**Learn:** backtest mechanics, transaction-cost naivety (say what you ignored!), survivorship bias in your ticker list — *knowing your backtest's flaws is the interview win, not the Sharpe*.

**Explain-it checkpoint:**
- List three ways this backtest lies to you.

---

**Total: ~33 hrs.** Interview one-liner: *"I built a small research pipeline — Parquet-partitioned daily data, vectorized signal computation (~100x over loops), a screening API, CI, deployed on AWS with freshness monitoring — because I wanted to understand the research-infra stack I was supporting from the outside."*

**How we work together:** same as the order book — pick a milestone, I explain concepts, review code, then grill you at the checkpoints.

**Sequencing with the order book:** order book first (C++ is the bigger gap), screener in weeks 3–4. Both fit inside the 4-week plan's hours.
