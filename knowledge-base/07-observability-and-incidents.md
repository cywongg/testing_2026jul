# Observability, Monitoring & Incident Response

*The Cubist role IS this topic. You have real experience — package it.*

## Core concepts
- Three pillars: metrics, logs, traces — when each answers the question
- Four golden signals: latency, traffic, errors, saturation; RED/USE methods
- Percentiles: why p99 ≠ average; histograms vs gauges vs counters (Prometheus types)
- Alert design: symptom-based (page) vs cause-based (dashboard); alert fatigue; runbooks
- SLI/SLO thinking; error budgets
- Incident process: detect → triage → mitigate → root cause → postmortem (blameless); mitigate ≠ fix
- Trading-specific monitoring: feed staleness, order reject rates, position reconciliation breaks, latency percentiles per venue, "is the market open and are we quoting?"
- Log hygiene: structured logs, correlation IDs, log levels in hot paths (allocation cost!)

## Interview questions
1. Design monitoring for a live pricing/execution system. What are your top 5 alerts?
2. How do you detect stale market data *before* users notice?
3. p50 fine, p99 10x worse. What causes that pattern? (GC, lock contention, cold cache, one bad node)
4. A PM says numbers "look wrong" — no error anywhere. Approach?
5. Walk me through your worst production incident.
6. When should an alert page vs email? How do you kill alert fatigue?
7. What makes a postmortem useful?

## Your work-experience examples
- **Grafana + alerting on order execution engine, "reduced issue resolution time":** quantify. What metrics? What alert caught what real incident?
- **L3 support for market making & quant research microservices:** pick your 3 best incidents and write them in STAR form. One should feature *you being wrong first* — honesty + learning reads senior.
- **Factor monitoring system:** monitoring OF research computations — staleness and correctness checks, not just uptime. Very relevant to Cubist "live analytics processes."

## Common follow-ups
- "What did you do in the first 5 minutes of that incident?"
- "How did you decide to mitigate vs keep debugging?" (market hours pressure — they want to hear rollback-first instinct)
- "What recurred? Why? What finally stopped it?"
- "How did you communicate with traders/PMs mid-incident?" (status cadence, no jargon, ETA honesty)

## Missing knowledge to refresh
- [ ] Prometheus internals-lite: pull model, PromQL basics (`rate()`, `histogram_quantile()`)
- [ ] Write 5 incident stories, STAR format, rehearsed out loud
- [ ] Distributed tracing concept (OpenTelemetry) — one-pager
- [ ] SLO/error-budget vocabulary — one-pager

## Notes template
```
### Incident story:
Situation (system, time pressure):
Detection (what fired / who noticed):
Triage path (hypotheses, in order):
Mitigation vs root cause:
Prevention shipped:
What I'd do differently:
```
