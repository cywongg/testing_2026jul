# Python Engineering & Research Computing

*Cubist: "new feature development in Python/C++." Research infra Python ≠ Flask scripting.*

## Core concepts
- Language internals: everything is an object, reference semantics, mutability gotchas (default args!), GIL
- Idioms: generators/iterators, context managers, decorators, comprehensions, `dataclasses`, typing/`mypy`
- Performance model: why pure-Python loops are slow; vectorization (NumPy) as the escape hatch; when to drop to C++ (pybind11 — conversational)
- NumPy: ndarrays, broadcasting, views vs copies
- pandas: DataFrame ops, `groupby`, `resample`, `merge` vs `merge_asof` (point-in-time joins — quant classic), handling NaN, timezone-aware timestamps
- `asyncio` vs threads vs `multiprocessing` — decision table
- Packaging & quality: `pyproject.toml`, virtualenvs, pytest (fixtures, parametrize), `ruff`/`black`
- Research-infra patterns: job runners, config-driven pipelines, caching intermediate results, reproducibility (seeds, pinned deps)

## Interview questions
1. Why is `def f(x, items=[])` a bug?
2. GIL: what does it actually lock? Why is NumPy still fast under it?
3. `merge` vs `merge_asof` — when is the second one mandatory? (as-of pricing!)
4. Compute 20-day rolling volatility per symbol on a 10M-row DataFrame — talk through it efficiently.
5. Generator vs list — memory implications for a tick-data reader.
6. How do you make a research pipeline reproducible?
7. Your pandas job OOMs on prod data. Options? (dtypes/categoricals, chunking, columnar formats, sampling)

## Your work-experience examples
- **Flask automation services (60% cycle reduction):** real Python services in prod — API design, error handling, retries against JIRA/Jenkins APIs.
- **Supporting quant research workloads on K8s:** you've *operated* research Python at scale; now add the *authoring* side via exercises.

## Common follow-ups
- "How did your Flask service handle a Jenkins outage mid-workflow?" (timeouts, retries, idempotency)
- "How would you test code that calls three external APIs?" (mocking, contract tests)
- "What dtype tricks cut DataFrame memory?" (float32, categoricals, downcasting)

## Missing knowledge to refresh
- [ ] pandas fluency drill: groupby/resample/merge_asof on real OHLCV data (exercise in C3 of gap analysis)
- [ ] NumPy broadcasting rules — do 20 exercises
- [ ] pytest fixtures + parametrize — use in your screener project
- [ ] One honest sentence on pybind11/Cython (what, when, not how)

## Notes template
```
### Pattern:
Naive way vs idiomatic way:
Perf/memory implication:
Where I used/will use it:
```
