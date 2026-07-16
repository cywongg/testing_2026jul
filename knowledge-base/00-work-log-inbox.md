# Work-Log Inbox — capture at work, file weekly

Your day job is a live interview-prep generator. Every incident, deploy, and slow query you touch is a future interview answer — *if you capture it while the details are fresh*. Details decay in ~48 hours.

**⚠️ Same compliance rule as the workbook:** concepts and magnitudes in your own words, at home. No code, configs, client data, or internal doc contents.

## Daily habit (5 min, end of day)

Append one entry per notable event below. Lower the bar — "notable" = anything you had to think about.

### Capture template
```
## YYYY-MM-DD — <one-line title>
What happened:
What I did / observed:
The underlying concept:          ← the interview-relevant part
Number worth remembering:        (rough magnitude is fine)
Routes to: <topic file(s)>
Question an interviewer could build from this:
```

## Routing table — where each type of event files

| At work today you... | File into |
|---|---|
| Handled an incident / outage / user report | `07-observability-and-incidents.md` (story bank if big) |
| Debugged slow queries, touched indexes/plans | `05-data-and-sql.md` |
| Touched threading, locks, async, perf of computation | `01-concurrency.md` |
| Debugged a Linux box, used strace/top/lsof, socket issues | `04-linux-and-networking.md` |
| Deployed, rolled back, changed config, K8s/Jenkins work | `06-infrastructure-and-delivery.md` |
| Touched pricing, market data, Greeks, corporate actions, order flow | `03-trading-systems.md` |
| Wrote/reviewed Python tooling | `08-python-for-research.md` |
| Wrote/reviewed C#/Java with an interesting design or memory angle | `02-cpp-and-memory.md` (translate: "how would C++ do this?") |
| Saw an algorithmic problem in business logic | `09-algorithms-and-ds.md` |
| Disagreed with someone, explained tech to a trader, led anything | `10-behavioral-and-stories.md` |

**Weekly review (Sun, 20 min):** move entries from this inbox into the destination file's notes template, then delete them here. Empty inbox = done. Anything that grew into a good story gets promoted to the story bank in `10`.

## What to *actively hunt for* at work (not just passively log)

These fill your known gaps — keep an eye out:

- **Anything C++-adjacent:** if any team near you owns C++ services (pricing libs often are), read one file of it; ask a dev one question about it. Translate one C# pattern you use into "how C++ would do it" per week.
- **Latency numbers:** whenever you see a latency figure (feed tick rate, query time, deploy duration, GC pause), log it. Interviewers love candidates who know real magnitudes.
- **Failure anatomy:** every incident, ask "what would have caught this earlier?" — that answer is Cubist interview gold ("development of better processes and tools").
- **The research workflow:** you support quant research apps — note what researchers actually *do* with them: what they run, what they wait on, what they complain about. That's your QRT-track domain knowledge, free.
- **Change management friction:** each time process slows you down, note whether it was risk-appropriate. Builds your senior-level "when is friction correct" answer.

---

<!-- ENTRIES BELOW — newest first -->
