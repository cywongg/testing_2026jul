# CV Defense Workbook

**The problem:** you did the work, but "I did X, improving Y by Z%" collapses under three follow-ups if you can't reconstruct the mechanics. Interviewers at quant shops *always* drill 3 levels deep on your own resume — it's the cheapest way to detect inflation.

**The fix:** for every bullet, know four layers:
1. **Context** — what system, who used it, what scale
2. **Mechanics** — what you *actually* changed, at code/config level
3. **Numbers** — where the metric came from, measured how, baseline what
4. **Alternatives** — what else you considered and why you didn't do it

If you can't fill a layer from memory, that's a **work errand**: look it up at your desk (see checklist below).

**⚠️ Compliance rule (you work at a bank):** collect *understanding*, not artifacts. Read code/dashboards/tickets at work and write down concepts, architecture shapes, and rough magnitudes in your own words at home. Never copy code, configs, client data, or internal docs into these notes.

---

## Bullet-by-bullet interrogation

### 1. L3 support — equity derivs market making & quant research microservices
**They will ask:** Draw the architecture. How many services? What talked to what, over what (RabbitMQ? REST? DB polling)? What was the worst recurring failure? What did "critical" mean — money impact of an hour of downtime?
**Look up at work:** the service topology (draw it from your team's wiki diagram — redraw from memory at home); ticket queue: your top 3 incident classes this year.
**Danger question:** "What's the difference between L1/L2/L3 in your org, and what could YOU change without a dev team?"

### 2. Market data connector reliability (pricing feeds, Greeks)
**They will ask:** Reliability improved *how* — reconnect logic? Heartbeats? Buffering? Failover? What protocol/transport? What did "unreliable" look like before — drops, staleness, wrong values? How was staleness detected?
**Look up at work:** the connector's reconnect/heartbeat mechanism; where sequence/staleness checks live; typical tick rate (msgs/sec) it handles.
**Danger question:** "Feed shows a price 5% off — connector bug, upstream bug, or real market move? How do you tell?"

### 3. Leverage certificate pricing, Europe → Asia
**They will ask:** What's a leverage certificate (30-second explanation for a non-derivatives person)? What's a dividend point index and why did Asia need it? What corporate actions did you handle and what does "handling" mean in code? What broke on go-live?
**Look up at work:** the exact corporate action types covered (dividend, split, rights?); one concrete Asia-specific difference (trading calendar? currency? index methodology).
**Danger question:** "Walk me through the pricing formula's inputs at a high level."

### 4. SQL optimization — 70% faster analytics
**They will ask:** Which query, what size table, what plan before/after? Which part of the 70% came from indexing vs rewrite vs pooling vs batching? 70% of what — one query, a batch job, a dashboard load?
**Look up at work:** the actual index definition you added (columns, order); one before/after execution plan; table row counts; what the baseline runtime was.
**Danger question:** "Why did the optimizer not use your index at first?" / "What did the composite index column order matter for?"

### 5. Multithreading — factor monitoring 5min → 5s
**They will ask:** The 60x math — how many cores? (60x from parallelism alone needs 60+ cores; if fewer, something else changed — batching, caching, IO overlap, algorithm. KNOW which.) How was work partitioned? What was shared and how synchronized? How did you prove results unchanged?
**Look up at work:** thread pool size/config; what the serial bottleneck actually was (CPU? per-factor DB calls?); host core count.
**Danger question:** "So was it really parallelism, or did you also remove redundant work?" (Honest decomposed answer >> defending "60x from threads.")

### 6. Kubernetes production support
**They will ask:** Cluster size (nodes, pods, on-prem or managed)? Name three real incidents and their root causes. Requests/limits policy? What's your CrashLoopBackOff triage path?
**Look up at work:** rough cluster scale; your last 3 K8s incidents from ticket history; what monitoring covers the cluster.
**Danger question:** "App ran fine on a VM, has p99 spikes in K8s — why?" (CPU limit throttling — check whether your clusters set limits.)

### 7. Flask automation — deployment cycles down 60%
**They will ask:** 60% of what, measured how — cycle time from ticket to prod? What steps were manual before? What does the service do when Jenkins/JIRA is down mid-flow? Who approves what now?
**Look up at work:** the before/after cycle time in real units (days→hours?); the retry/failure handling in your code; what's still manual and why.
**Danger question:** "You automated change management at a bank — how did you keep it compliant?"

### 8. Knapsack — stamp duty claims, 40% improvement
**They will ask:** Define the problem precisely: items? weights? values? capacity = quarterly limit? Exact DP or heuristic? Input sizes (does DP table fit)? 40% of *what* — tax recovered, or troubleshooting ease (the bullet says both — pick and defend)?
**Look up at work:** the actual constraint numbers (how many claims/quarter, limit size); whether it's 0/1 knapsack or a variant; how results are validated.
**Danger question:** "Why not greedy by value density? Give a case where greedy fails here."

### 9. Grafana monitoring — order execution engine
**They will ask:** Which 5 metrics did you choose and why? What alert caught a real incident — tell that story. Resolution time reduced from what to what? Counter, gauge, or histogram for order latency — and why?
**Look up at work:** dashboard panel list; alert rules and thresholds; one incident the alerting caught early.
**Danger question:** "What alert did you tune down or delete because it was noise?" (Shows maturity.)

---

## ☑️ This-afternoon checklist (at your desk, ~45 min total)

Quick lookups, in priority order — jot rough answers on paper/phone, transfer to notes tonight:

- [ ] **Core count** of the factor-monitoring host + thread pool size (kills or saves your 60x story) — 5 min
- [ ] **The index** you added: columns + order; skim one query plan — 10 min
- [ ] **Connector**: find the reconnect/heartbeat/staleness logic, note the mechanism name — 10 min
- [ ] **K8s**: node/pod counts; search tickets for your last 3 K8s incidents — 5 min
- [ ] **Grafana**: open your execution-engine dashboard, list the panels and alert rules — 5 min
- [ ] **Deployment cycle**: before/after in real units for the Flask automation — 5 min
- [ ] **Knapsack**: input sizes and quarterly limit magnitude — 5 min

Tonight: write what you found into each story's notes template (`knowledge-base/10` + relevant topic file). Anything you *couldn't* find becomes tomorrow's 10-minute errand.

---

## Rehearsal protocol (now in the 4-week plan)

- **Week 1:** complete the afternoon checklist + layers 1–3 for bullets 4, 5, 9 (your three strongest).
- **Week 2:** layers 1–4 for all 9 bullets; tell bullets 4/5/9 to me — I'll ask the danger questions.
- **Week 3:** re-tell without notes; I escalate to hostile-interviewer mode.
- **Week 4:** full mock includes a random CV bullet deep-dive.

**Pass bar per bullet:** you can go 3 follow-ups deep without "I don't remember," and every number has a measurement story or an honest reframe ("~60x wall-clock, of which parallelism gave ~8x on 8 cores and eliminating redundant DB calls gave the rest").
