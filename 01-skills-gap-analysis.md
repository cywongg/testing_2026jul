# Skills Gap Analysis — Joey Wong

**Benchmark roles:**
- **Near-term (4 weeks):** Cubist Systematic Strategies — Research Technology Support / Quant Developer (HK)
- **Long-term (2 years):** Senior Software Engineer — Quant Research Framework (QRT-style)

**Your profile in one line:** 4 years of L3 production support + DevOps on equity derivatives market making and quant research systems (Java/C#), with Python automation, K8s ops, and SQL tuning. Strong support/reliability DNA — exactly what Cubist's L2/L3 role wants. The gaps are C++ depth, low-latency fundamentals, and framework-design maturity for the senior QRT track.

**Confidence scale:** 1–10 (10 = could answer senior-level follow-ups cold in an interview).

---

## Category A — Skills you possess but need refreshing

### A1. SQL & data performance
- **Confidence:** 8/10
- **Evidence:** "Optimized SQL query performance through indexing, query tuning, connection pooling and batch processing, improving analytics performance by 70%."
- **Study plan:** Refresh execution plans, index types (clustered vs non-clustered, covering), window functions, CTEs, isolation levels. Be able to *explain the 70% win mechanically* (what index, what plan change, why).
- **Exercise:** Take a 10M-row synthetic trades table (generate with Python), write 5 analytics queries, make each 10x faster, document before/after plans.
- **Hours:** 8–10

### A2. Production support / incident response (L2/L3)
- **Confidence:** 8/10
- **Evidence:** "Delivered Level 3 production support and bug fixes... troubleshooting critical production issues... global real-time trading systems." This is the core of the Cubist JD.
- **Study plan:** You do this daily — the refresh is *storytelling*. Write out 5 incident stories in STAR format: detection → triage → root cause → fix → prevention. Include one where you were wrong first.
- **Exercise:** Mock incident drill: have me play a PM reporting "prices look stale in Asia open" — walk the triage tree out loud.
- **Hours:** 6

### A3. Kubernetes & deployment operations
- **Confidence:** 7/10
- **Evidence:** "Supported production Kubernetes infrastructure powering quantitative research applications... managing deployments, troubleshooting incidents."
- **Study plan:** Refresh internals you use but may not articulate: scheduler, liveness vs readiness probes, resource requests/limits and OOMKills, rolling vs blue-green deploys, debugging CrashLoopBackOff.
- **Exercise:** On a local kind/minikube cluster, deploy a Flask app, break it 5 ways (bad probe, OOM, image pull, config, DNS) and fix each from kubectl output alone.
- **Hours:** 10

### A4. Python for tooling & automation
- **Confidence:** 7/10
- **Evidence:** "Developed Python services using Flask to automate software delivery workflows across JIRA, Jenkins... reducing deployment cycles by 60%."
- **Study plan:** Refresh idiomatic Python: generators, context managers, decorators, typing, `asyncio` basics, pytest. Cubist expects fluency, not just scripting.
- **Exercise:** Rebuild one of your Flask automation services as a small clean repo: typed, tested, packaged with `pyproject.toml`, CI via GitHub Actions.
- **Hours:** 12

### A5. Monitoring & observability
- **Confidence:** 7/10
- **Evidence:** "Implemented Grafana-based monitoring and alerting for order execution engine." JD explicitly asks for "system monitoring, including development of better processes and tools."
- **Study plan:** Refresh the four golden signals, RED/USE methods, alert design (symptom vs cause), Prometheus data model, SLO thinking.
- **Exercise:** Add Prometheus + Grafana to your order book project (below): latency histograms, order rates, alert on p99 breach.
- **Hours:** 8

### A6. CI/CD & SDLC
- **Confidence:** 7/10
- **Evidence:** Jenkins, Git, Ansible, Puppet, change-management automation. JD: "familiarity with software delivery lifecycle and production deployment," "configuration and change management."
- **Study plan:** Refresh vocabulary: trunk-based vs gitflow, canary/blue-green, rollback strategies, artifact versioning, config-as-code rationale.
- **Exercise:** Write the release/rollback runbook for your side project as if it were a prod trading service.
- **Hours:** 5

**Category A total: ~50 hours**

---

## Category B — Skills you partially possess and need strengthening

### B1. C++ (the #1 priority)
- **Confidence:** 4/10
- **Evidence:** Coursework in C ("Computer Systems Programming"), listed C/C++, and the limit order book project. But no professional C++ — and Cubist says "fluency with C++" while your day job is Java/C#.
- **Study plan:** Focus on interview-relevant modern C++: RAII, smart pointers, move semantics, rule of five, `const` correctness, STL containers and their complexities/memory layout, templates basics, undefined behavior classics. Then performance: cache lines, false sharing, allocation avoidance.
- **Exercise:** The limit order book project (see `projects/limit-order-book.md`) *is* the exercise — built step by step with me, so you can defend every design choice.
- **Hours:** 50–60 (25 in the 4-week window, rest ongoing)

### B2. Multithreading & concurrency (cross-language)
- **Confidence:** 5/10
- **Evidence:** "Delivered multithreading performance improvements on factor monitoring system, reducing runtime from 5 minutes to 5 seconds" — a great story, but you must survive follow-ups: what synchronization, what was the bottleneck, why 60x?
- **Study plan:** Threads vs processes, race conditions, mutexes vs atomics, memory model basics (happens-before), thread pools, lock-free queue concept, Java `ConcurrentHashMap`/`CompletableFuture` vs C++ `std::atomic`/`std::mutex`, Python GIL.
- **Exercise:** Write a multi-producer/single-consumer market data queue twice: once with a mutex, once with atomics; benchmark both and explain the difference.
- **Hours:** 20

### B3. Trading systems & market microstructure
- **Confidence:** 5/10
- **Evidence:** Strong *derivatives* exposure (market making support, Greeks, pricing feeds, leverage certificates, corporate actions) — but Cubist is *systematic/HFT-adjacent*: order lifecycle, tick-to-trade, exchange connectivity, market data protocols.
- **Study plan:** Order types and lifecycle, matching engine mechanics (price-time priority), market data feeds (L1/L2/L3, ITCH/OUCH conceptually), FIX basics, what "co-located low-latency" implies, backtesting vs live research infra.
- **Exercise:** Explain, on a whiteboard, the full path of an order from strategy signal to exchange ack — every system, every latency source.
- **Hours:** 15

### B4. Linux / systems internals
- **Confidence:** 5/10
- **Evidence:** UNIX listed, C systems coursework, K8s ops implies Linux use — but L3 support at a shop like Cubist means `perf`, `strace`, `tcpdump`-level debugging.
- **Study plan:** Processes/threads/scheduling, memory (virtual memory, page cache, OOM killer), file descriptors, sockets, and the diagnostic toolkit: `top/htop`, `strace`, `lsof`, `ss`, `perf`, `/proc`.
- **Exercise:** Given a "slow process" scenario (I'll simulate one in a container), diagnose CPU-bound vs IO-bound vs lock contention using only CLI tools.
- **Hours:** 15

### B5. System design for research/data platforms
- **Confidence:** 5/10
- **Evidence:** You've *operated* research infrastructure (K8s, RabbitMQ, S3, Consul) but haven't *designed* it — required for the QRT senior role.
- **Study plan:** Design patterns for research frameworks: job schedulers/DAGs, data versioning, feature stores, backtest farms, caching layers, market data storage (time-series DBs, columnar formats like Parquet).
- **Exercise:** Design doc: "Backtesting platform for 50 researchers, 10 years of tick data" — capacity estimates, storage layout, scheduling, failure handling. I'll review it like a staff engineer.
- **Hours:** 20 (mostly in the 2-year track)

### B6. Networking
- **Confidence:** 4/10
- **Evidence:** Nginx, market data connector work — implies exposure, but no evidence of TCP/UDP-level understanding, which low-latency interviews probe.
- **Study plan:** TCP vs UDP (why market data is often UDP multicast), handshakes, Nagle, socket buffers, what kernel bypass means (conceptual), multicast gap recovery.
- **Exercise:** Write a Python UDP multicast publisher/subscriber for fake ticks; kill and restart the subscriber and handle sequence gaps.
- **Hours:** 12

**Category B total: ~135 hours (≈60 in the 4-week window)**

---

## Category C — Skills you're genuinely missing

### C1. Low-latency / performance engineering
- **Confidence:** 2/10
- **Evidence:** None on resume. JD: "co-located low-latency systems a strong plus."
- **Study plan:** Mechanical sympathy: CPU caches, branch prediction, NUMA, memory allocation costs, kernel vs user space, busy-polling vs interrupts. You need *conversational* competence in 4 weeks, not implementation mastery.
- **Exercise:** Benchmark your order book: measure adds/cancels per second, profile with `perf`, remove one allocation from the hot path, and quantify the win.
- **Hours:** 25 (10 in the 4-week window)

### C2. Cloud (AWS/GCP)
- **Confidence:** 3/10
- **Evidence:** S3 only. JD: "cloud experience is a strong plus." On-prem K8s ≠ cloud.
- **Study plan:** AWS core: EC2, S3 (you have this), IAM, VPC basics, EKS vs your on-prem K8s, spot instances for research compute (a very quant-shop topic).
- **Exercise:** Deploy your stock screener to AWS free tier (EC2 or ECS + S3), write down every concept you had to learn.
- **Hours:** 20 (8 in the 4-week window)

### C3. Quantitative/numerical Python stack
- **Confidence:** 3/10
- **Evidence:** Flask automation is not numerical computing. Research Engineer roles expect pandas/NumPy fluency at minimum.
- **Study plan:** NumPy vectorization (why loops are slow), pandas (groupby, resample, merge_asof — the quant workhorse), basic time-series handling, matplotlib.
- **Exercise:** Compute rolling volatility, VWAP, and simple momentum signals on real daily data (yfinance) — first in loops, then vectorized; compare runtimes.
- **Hours:** 20 (10 in the 4-week window)

### C4. Algorithms & DS interview readiness
- **Confidence:** 4/10 (knapsack story is good evidence of applied skill; timed-interview form is untested)
- **Evidence:** "Knapsack optimization algorithm for quarterly limit allocation" — excellent applied story. But quant dev interviews include timed coding: heaps, hash maps, two pointers, intervals, order-book-style problems.
- **Study plan:** Focused 40-problem set skewed to quant-dev patterns: heaps/priority queues, sorted containers, sliding windows, design problems (LRU cache, rate limiter, time-based KV store).
- **Exercise:** 2 timed problems/day, 5 days/week, in C++ and Python alternating. Track misses.
- **Hours:** 30 in the 4-week window, ongoing after

### C5. Framework/API design & senior-level leadership (QRT track)
- **Confidence:** 2/10
- **Evidence:** All resume bullets are support/extend/optimize — none are "designed and owned." Senior Quant Research Framework roles require owning APIs used by researchers.
- **Study plan:** API design principles, backwards compatibility, versioning, writing design docs and RFCs, code review leadership, mentoring. Read one production research framework's public design (e.g., Airflow architecture docs, or an open-source backtester like Nautilus Trader).
- **Exercise:** Write and circulate a real design doc at SocGen for something you'd improve; drive it to a decision. (Real ownership beats any side project for the 2-year goal.)
- **Hours:** 40+ over 2 years

**Category C total (4-week slice): ~60 hours**

---

## Budget reality check

4 weeks × ~20 hrs/week ≈ 80 hours available alongside a full-time job.

| Priority | What | Hours |
|---|---|---|
| 1 | C++ via order book project (B1) | 25 |
| 2 | Algorithms in C++/Python (C4) | 20 |
| 3 | Concurrency (B2) | 10 |
| 4 | Trading systems concepts + story prep (B3, A2) | 10 |
| 5 | Linux/networking triage (B4, B6) | 8 |
| 6 | Numerical Python (C3) | 7 |

Everything in Category A except story prep gets *light* refreshing — you use those daily. Details in `02-four-week-plan.md`.
