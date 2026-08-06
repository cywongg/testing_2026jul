# Weekly Review & Habit Tracking — the hub

Ties together the systems already built (`05-dsa-learning-loop.md`, `04-system-design-learning-system.md`, project `BUILD-LOG.md` files, Notion DB) into one Sunday ritual, plus a minimal habit tracker. Nothing here replaces those docs — this is the 10,000-ft view that sequences them.

## The core mistake this avoids

"One spaced-repetition system for everything" sounds efficient but fails, because content types need different review vehicles — cramming judgment calls into daily flashcard intervals is as wrong as never revisiting discrete facts. Match vehicle to content:

| Content type | Example | Vehicle | Rhythm |
|---|---|---|---|
| Atomic fact | pandas idiom, C++ syntax, an op name | Notion Syntax Traps | On-demand; pre-interview skim only — never daily |
| Discrete problem | one DSA question | Notion DS&A + WRD field | Real spaced dates: 1d (Failed) / 3d (Shaky) / 2w (Solid) |
| Concept / judgment call | "why tmp-swap write", "why groupby before rolling" | Q&A briefs in project docs + hand-drawn skeleton pages | Milestone-boundary brain-dump-diff → weekly → pre-interview |
| System design topic | message queues, caching, CAP | Heptabase cards | Weekly touch + monthly full mock |

You already built all four columns. This file is just the traffic light between them.

## Nightly (already running, ~10 min) — the input to Sunday

1. Blank-page recall: what did I fix/learn today?
2. Diff against notes/chat; mark ONLY misses in red.
3. Red marks → this week's scrap gap-list (one running note, not per-day files).
4. Tomorrow's first task, one line.
5. "Shutdown complete."

**Rule: the gap-list is never more than 7 days old.** Every item is triaged at Sunday review — fixed on the spot or promoted into a permanent doc. Then the scrap is wiped. An ever-growing "things I don't know" list is demoralizing clutter, not a tool; the whole point of the weekly cap is that gaps get *resolved*, not accumulated.

## Sunday review (~35 min, fixed slot — same time every week)

| Step | Time | What | Reference |
|---|---|---|---|
| 1. Habit grid glance | 2 min | Look at the week's paper grid. Note the pattern, no judgment. | below |
| 2. DSA | 10 min | Promote 🌱 pattern candidates (2nd-problem confirms), classification drill (8–10 titles, name pattern, 30s each), queue hygiene | `05-dsa-learning-loop.md` §2 |
| 3. System design | 10 min | Review/update Heptabase cards touched this week; if a session happened, file its cheat-sheet card | `04-system-design-learning-system.md` |
| 4. Projects | 8 min | Skim this week's `BUILD-LOG.md` entries (screener + order book); promote any generalizable insight to `knowledge-base/`; confirm Q&A briefs match reality | `projects/*/BUILD-LOG.md`, `projects/*.md` |
| 5. Gap-list triage | 5 min | Each red-marked item from the week: fix now (quick) or promote to a permanent doc. Wipe the scrap after. | this file |

Total: ~35 min, once a week, one sitting. If short on time, steps 2–4 compress before step 1 and 5 get cut — habit glance and gap triage are the cheapest to skip once, but shouldn't be skipped twice running.

## Habit tracker — paper, small, visible

**Format:** one page per week, hand-drawn grid — rows = habits, columns = Mon–Sun, checkbox per cell.

**Track 4–6 items max** (adding more kills adherence — this is the single most common reason trackers get abandoned):

```
              Mon Tue Wed Thu Fri Sat Sun
Wake anchor    ✓   ✓   ✓   ✓   ✗   ✓   ✓
SOLVE block    ✓   ✓   ✓   ✗   ✓   ✓   ✓
10-min close   ✓   ✓   ✓   ✓   ✓   ✓   ✓
DSA rep        ✓   ✗   ✓   ✓   ✓   ✗   ✓
No screens 19h ✓   ✓   ✗   ✓   ✓   ✓   ✓
```

**Why paper, not an app:** a digital tracker adds a screen-touch at exactly the moment (bedside) you're trying to eliminate screens, and checking an app is a decision point that can be skipped invisibly. A paper grid on the desk is glanceable with zero friction and the visible unbroken chain is its own reward — well-supported territory, but only stays motivating if the list is short enough to actually keep. Five green rows all week is instant, visible proof; twelve tracked habits with three broken chains is discouraging noise.

**One rule for missed days:** never let a miss cascade — a single ✗ is data, not a verdict. The only thing that matters is not missing the *same* habit twice in a row.

## What this file is NOT

- Not a new spaced-repetition engine — DSA's WRD field and Syntax Traps already do that job correctly.
- Not a place to log content — that stays in Notion / Heptabase / BUILD-LOG.
- Not a daily ritual — nightly close stays as-is; this is purely the weekly traffic light plus the habit grid.
