# 4-Week Interview-Ready Plan (Cubist-optimized)

Budget: ~20 hrs/week alongside full-time work. Daily rhythm on weekdays: 1 timed algo problem (30 min) + 2 hrs main track. Weekends: 4–5 hr project blocks.

**Daily at work (10 min, doesn't count against budget):** work-log capture (`knowledge-base/00-work-log-inbox.md`) + any open CV-audit errands from `03-cv-defense-workbook.md`. Sunday: 20-min inbox review, file entries into topic notes.

## Week 1 — C++ foundations + story bank
| Track | Work | Hrs |
|---|---|---|
| C++/project | Order book M1–M2 (types, add/cancel) + RAII/smart pointers/move semantics study | 10 |
| Algorithms | 5 problems: heaps + hash maps, alternate C++/Python | 3 |
| Stories | Write incident stories 1–3 (`knowledge-base/10`); CV workbook: afternoon checklist + layers 1–3 for bullets 4/5/9 (`03-cv-defense-workbook.md`) | 3 |
| Refresh | SQL: re-derive your 70% win, read execution plans (A1) | 3 |

**Exit bar:** cancel path explained cold; 3 stories written; can explain your best index win mechanically.

## Week 2 — Matching engine + concurrency
| Track | Work | Hrs |
|---|---|---|
| C++/project | Order book M3–M4 (matching + tests + sanitizers) | 10 |
| Concurrency | Study `knowledge-base/01`; decompose the 5min→5s story to survive follow-ups; mutex-vs-atomic queue exercise | 5 |
| Algorithms | 5 problems: sliding window + design (LRU cache, time-KV) | 3 |
| Trading | `knowledge-base/03`: order lifecycle, FIX one-pager, gap recovery | 2 |
| CV defense | All 9 bullets to layer 4; tell bullets 4/5/9 to me — I ask the danger questions | 2 |

**Exit bar:** narrate a match tick-by-tick; answer "was your 60x really parallelism?"; LRU cache in 25 min; survive 3 follow-ups on your three strongest bullets.

## Week 3 — Performance + Python research stack
| Track | Work | Hrs |
|---|---|---|
| C++/project | Order book M5 (benchmark, perf, one measured optimization) → README with numbers | 7 |
| Python | Screener M1–M2 (Parquet ingest + vectorized signals) | 8 |
| Linux/net | `knowledge-base/04` drills: strace/perf session, socket-buffer story, TCP vs UDP | 3 |
| CV defense | Re-tell all 9 bullets without notes; I run hostile-interviewer mode | 1 |
| Algorithms | 5 problems: merge-K-streams, monotonic deque, top-K | 2 |

**Exit bar:** quote your order book's ops/sec and the optimization story; rolling vol per symbol vectorized without googling.

## Week 4 — Integration + mock interviews
| Track | Work | Hrs |
|---|---|---|
| Python/cloud | Screener M3–M5 lite (API + tests + minimal AWS deploy) | 8 |
| Mocks | 3 sessions with me: (1) C++/systems deep-dive, (2) incident triage roleplay ("prices stale at Asia open"), (3) behavioral + why-Cubist triad + random CV-bullet deep-dive | 5 |
| Algorithms | 5 problems, all timed, mixed patterns | 3 |
| Polish | GitHub cleanup, pin repos, resume tweak: add order book benchmarks, reposition screener | 2 |
| K8s/monitoring | Skim refresh `knowledge-base/06`–`07`; rehearse Grafana story | 2 |

**Exit bar:** pass all three mocks; both repos public with benchmark READMEs; apply.

## Standing rules
- Every algo miss goes into the notes template in `knowledge-base/09` with a redo date.
- Every Explain-it checkpoint happens out loud (to me), not in your head.
- If a week slips, cut screener scope, never order book — C++ is the gating skill for this JD.

---

# 2-Year Roadmap → Senior SWE, Quant Research Framework (QRT-style)

**What "senior framework engineer" requires beyond the above:** design ownership, API stewardship for researcher users, performance engineering depth, and influence.

## Months 1–3: Land the pivot
Get into a quant-dev/research-tech seat (Cubist-style). Nothing accelerates you like proximity to real research infra.

## Months 3–9: Depth
- C++ to production level: read *Effective Modern C++*; contribute C++ at work or to an open-source trading/research project (e.g., Nautilus Trader).
- Low-latency fundamentals (C1): caches, NUMA, kernel bypass conceptually → measured experiments on your order book.
- Numerical stack maturity: pandas/NumPy → Arrow/Polars; understand a real feature-store/backtest architecture.

## Months 9–18: Ownership
- Own a component end-to-end at work: design doc → review → build → operate. *This is the resume line you're missing* — everything current says "supported/improved," senior requires "designed/owned."
- Framework skills: API versioning, backwards compatibility, deprecation policy, docs for researcher users.
- System design practice: one design doc per quarter (backtest farm, tick store, research job scheduler) — I'll review each.

## Months 18–24: Senior signals
- Mentor someone; lead an incident review process or platform migration.
- Interview prep for senior loops: architecture interviews, "design a research platform," staff-level behavioral (influence without authority).
- Target applications: QRT, Point72/Cubist internal moves, Squarepoint, Balyasny — framework/platform teams.

**Checkpoints with me:** quarterly skills-gap re-score against `01-skills-gap-analysis.md` — confidence numbers should move ~+1 per quarter in Category B/C.
