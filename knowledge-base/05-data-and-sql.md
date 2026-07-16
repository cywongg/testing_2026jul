# Data Engineering & SQL

*Your 70% optimization story lives here — make it bulletproof.*

## Core concepts
- Indexing: B-tree, clustered vs non-clustered, covering indexes, composite index column order, when indexes hurt (writes)
- Execution plans: seq scan vs index scan vs index-only; join algorithms (nested loop, hash, merge)
- Query patterns: window functions, CTEs, `EXISTS` vs `IN`, avoiding N+1
- Transactions: ACID, isolation levels and their anomalies (dirty/non-repeatable/phantom reads), locking vs MVCC
- Connection pooling (you used it — know *why*: connection setup cost, DB max connections)
- Batch processing: round-trip amortization, bulk insert paths
- Time-series/quant data: why row-store RDBMS struggles with tick data → columnar (Parquet), kdb+ (name-drop level), partitioning by date/symbol
- Data quality in research pipelines: survivorship bias, point-in-time correctness, lookahead

## Interview questions
1. A query got slow last week. Diagnose it. (plan change? stats stale? data growth? parameter sniffing?)
2. Design indexes for: `WHERE symbol = ? AND trade_date BETWEEN ? AND ? ORDER BY ts`.
3. Explain isolation levels and give an anomaly each prevents.
4. Why connection pooling? What breaks with 1000 direct connections?
5. How would you store 10 years of tick data for research access?
6. `DELETE` vs `TRUNCATE`; when is a soft delete better?
7. What is point-in-time correctness and why do backtests die without it?

## Your work-experience examples
- **70% analytics speedup:** decompose the win — which part came from indexing vs query rewrite vs pooling vs batching? Have one concrete before/after query and plan in your head.
- **Large-scale trading datasets:** sizes, growth rate, retention — know your numbers.
- **Batch processing:** what batch size and why; what happens when a batch fails halfway (idempotency).

## Common follow-ups
- "Show me the actual index you added and the plan change."
- "Batching improves throughput — what did it do to latency and failure blast radius?"
- "Would you still use a relational DB for this today? What else?"

## Missing knowledge to refresh
- [ ] Read execution plans fluently in one engine (pick the one you used at SocGen)
- [ ] Parquet/columnar mental model: column pruning, predicate pushdown, compression
- [ ] `merge_asof`-style point-in-time joins (pandas) — the quant data interview classic
- [ ] One page on kdb+/q — what it is, why quant shops use it

## Notes template
```
### Pattern:
Problem it solves:
Cost/tradeoff:
My concrete example (query, sizes, before/after):
```
