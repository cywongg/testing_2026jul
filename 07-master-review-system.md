# Master Review System — the hub of hubs

Ties `05-dsa-learning-loop.md`, `04-system-design-learning-system.md`, `06-weekly-review-and-habits.md`, `knowledge-base/`, and work notes into one coherent whole. Read this when you're unsure *where something goes* or *when to review it*.

## The First Law (governs every stream, no exceptions)

**Attempt blank before you look anything up. Always.** DSA problem, system design topic, project concept, work incident — the order is never negotiable: recall → then check. Checking first isn't a shortcut, it's skipping the part that causes learning. You already do this correctly in DSA's REBUILD step — it's now promoted to a rule that applies everywhere, including tonight's habit-tracker page and next week's blog draft.

---

## 1. Spaced repetition, unified — without merging content

**Wrong model:** one system holding everything (DSA + system design + project internals in one table). Content shapes differ too much — a DSA problem and "why tmp-swap write" don't fit the same row.

**Right model:** each stream keeps its own content home (Notion DS&A rows, Heptabase cards, project Q&A briefs) — but every item also gets **one row in a new cross-stream index**: **Master Review Queue** (just created, under your Job Hunting page in Notion). It doesn't hold content, only a pointer + stage:

| Name | Stream | Stage | Next Review | Link | One-liner |
|---|---|---|---|---|---|
| Sliding window: monotonicity | DSA | +1 Week | 2026-08-02 | (DSA row url) | breaks with negatives |
| Message queues delivery guarantees | System Design | +1 Day | 2026-07-27 | (Heptabase card) | at-least-once = idempotent consumers |
| tmp-swap partition write | Project: Screener | +2 Weeks | 2026-08-09 | (BUILD-LOG entry) | mailbox not whiteboard |

**The stage ladder (also just added to your Notion DS&A database's new "Stage" field, since you were right that WRD alone didn't show progression):**

```
New → +1 Day → +1 Week → +2 Weeks → +1 Month → Mastered
```

**Promotion rule:** pass a blank-recall attempt → advance one stage, set Next Review to that offset from today. **Demotion rule:** fail → drop straight back to `+1 Day`, no partial credit. This is a standard Leitner-box schedule; the only engineering choice was making the stages *visible* instead of buried in one date field.

**How this answers "should system design integrate with DSA's recall grid":** not by merging tables — by both having a row in the *same* Review Queue. Sort that queue by `Next Review` and you get one unified daily/weekly due-list spanning DSA, system design, and both projects, without forcing heterogeneous content into one schema.

**How this facilitates interview prep specifically:** before any interview, open Master Review Queue, sort by `Stage` ascending (weakest first) or filter `Next Review ≤ today`. That's your entire triage list across every stream you've built, generated in one view — this is the concrete payoff of the index existing at all.

**"I think I can review by filtering recent notes" — partially right, one correction:** recency filtering is good **capture hygiene** (catches things that never got filed) but is the wrong lens for **learning** — recent ≠ fragile. A concept from 3 weeks ago you keep forgetting needs review *more* than yesterday's fresh capture. Use recency-filtering weekly to catch stragglers; use the Stage/Next-Review sort for actual study prioritization.

---

## 2. Work notes ↔ knowledge-base integration

You already built the router: **`knowledge-base/00-work-log-inbox.md`**. It was designed for exactly this — work events flow in, get routed by type to the right topic file, and generalizable insights get promoted weekly. The only piece missing was *where at-work capture physically happens*, since OneNote (not this Notion workspace) is your work tool.

**Answer: OneNote is the at-work capture surface. It feeds the router; it doesn't replace it.**

Recommended OneNote structure (3 sections):

| Section | Purpose | Reviewed how |
|---|---|---|
| **Standups & Requests** | One page per day: today's standup line, active asks | Daily, operational — not spaced-repeated |
| **Active Projects** | One page per ongoing work project/request (see §5) | Daily, operational |
| **Learned Today** | Quick capture: concepts, incidents, pitfalls — concept-level only per your compliance rule (no code/configs/client data) | Promoted weekly into `knowledge-base/` + a new Master Review Queue row, same as the inbox file already describes |

**Format for "Learned Today" — yes, Q&A, and yes toggle-able:** OneNote supports collapsible sections. Template per entry:

```
▸ [Topic] — one-line title
  Q: what would an interviewer ask about this?
  A: my answer, 2-3 lines
  Routes to: knowledge-base/0X-topic.md
```

Collapsed by default = you can scan a week of titles fast; expanded = full self-test, exactly like the toggle-based skeleton you used in the order book project. This IS your "ask myself and recall right before interview" format — the collapsed title is the prompt, the body is the answer key.

**Should you review previous OneNote or focus on new?** Do one 30-minute pass: skim existing pages, and for each item ask the same question as always — *"would this help on something I've never seen?"* Yes → promote to knowledge-base now. No → archive, don't drag it forward. Don't rebuild OneNote's history; triage it once, then run the new 3-section structure going forward.

---

## 3. Blog post — criteria, and should you even bother

**Promote a knowledge-base/BUILD-LOG entry to a public post only if all three hold:**

1. **Generalizable** — useful to a stranger, not just "how my code works" (e.g. "silent failures that exit 0" — yes; "my ticker list has 503 entries" — no)
2. **Confirmed, not fresh** — it's survived at least one weekly promotion pass or a 🌱→confirmed cycle, so it's not still shifting
3. **Already being rehearsed** — it appears in your CV defense workbook or a knowledge-base "interview questions this answers" section

If a piece clears all three, writing it up is **free extra rehearsal** — full-explanation writing is a strong generation exercise, and the finished post becomes your best possible pre-interview reading (better than raw notes, because you already stress-tested the explanation on an audience of one: yourself). Should you do it: yes, lightly — 4–6 posts over the 2-year horizon, not a running obligation. Candidates right now: the silent-failure/exit-0 incident, store-long-pivot-wide, the O(n²) concat bug. Don't force more than that.

---

## 4. CV — review or rebuild

**Review, don't rebuild.** You have real new evidence since `01-skills-gap-analysis.md` and `03-cv-defense-workbook.md` were written (M1–M4 shipped, a C++ project underway). Spend 30 minutes: reread both docs, bump confidence scores where you now have evidence, add one bullet if the screener project is resume-worthy yet. Do **not** redo the gap analysis from scratch — the frame was correct; it needs a data refresh, not a redesign. (Same principle as "stop redesigning the learning system, do reps" — applies to documents too.)

---

## 5. Work task capture — "log everything for every project/request"

Lightweight template, one OneNote page ("Active Projects," from §2), one block per request:

```
▸ [Requester] — [one-line ask]           Status: 🟡 in progress
  Deadline:
  Next action:
  Notes: (grows as you work it)
```

Collapse completed ones weekly rather than deleting — a paper trail of "what I actually delivered" is CV-defense-workbook material six months from now (ties back to §4).

---

## 6. A6 notebook — habit tracking with implementation intentions

Your instinct — "know WHEN within the day I execute a habit, then track it" — is precisely **implementation intentions** (if-then planning), one of the best-supported behavior-change techniques that exists: a habit paired with a specific trigger is followed through far more reliably than a vague intention. Build the trigger into the habit's definition, not as a separate plan.

**Weekly page (habit grid, from `06-weekly-review-and-habits.md`, now with triggers attached):**

```
Habit (trigger → action)              Mon Tue Wed Thu Fri Sat Sun
Alarm → outside light 10min            ✓   ✓   ✓   ✗   ✓   ✓   ✓
Wake block → SOLVE 25min                ✓   ✓   ✗   ✓   ✓   ✓   ✓
7pm home → 10min close, no screens      ✓   ✓   ✓   ✓   ✓   ✓   ✓
After lunch → 10min personal task       ✓   ✗   ✓   ✓   ✓   ✓   ✗
```

4–6 rows max (per §06 — more kills adherence).

**Daily page (new — the work-day planning piece you're asking for):**

```
[date]

STANDUP LINE (write first thing, before checking anything else):
  Yesterday: ...
  Today: ...
  Blocker: ...
  → rehearse in Teams prep slot at ___

PERSONAL GOAL TODAY (one thing, one time slot):
  Task: ________________   Slot: after lunch / ___
  (tidy OneNote / review CV / etc — small, phone-doable is fine)

BLOCK SCHEDULE (45 min default, interruption-tolerant — see §7):
  09:00 ▢____________  09:45 ▢____________  10:30 ▢____________

EOD LOG (fixed time, e.g. 17:45 — set a phone reminder):
  Done today: ______________________
  Tomorrow's first task: ___________
```

The standup line is deliberately the FIRST thing written, before anything else pulls your attention — capturing it decided removes the "what do I say" scramble later, same mechanism as writing tomorrow's task the night before.

---

## 7. Work-day block structure — interruption-tolerant, not interruption-proof

**Wrong model:** 45-minute blocks as a hard contract that "fails" when interrupted. In an L2/L3 support role, interruptions ARE the job — a block system that breaks on contact with reality will be abandoned in a week.

**Right model — treat your day like the incident log you already understand (`knowledge-base/07-observability-and-incidents.md`):** the block is a *plan* (like an SLO), interruptions are *incidents* — expected, loggable, not failures.

```
09:00 block: [finish ingest bug fix]
   → interrupted 09:20, one word: "prod alert"
   → resumed 09:35
   → block carries 10 min over to next slot, noted, not abandoned
```

One word per interruption is enough — it costs nothing, and six months from now a week of interruption words is itself useful data (what actually eats your day) and occasionally BUILD-LOG-worthy (a real incident story).

**Notifications:** set exactly two fixed daily reminders — one at the EOD log time (§6), one as a standup-prep nudge shortly after arriving. More than two fixed alarms competes with focus instead of protecting it.

---

## Summary — what changed today

- Notion DS&A database: added explicit **Stage** field (New→+1d→+1w→+2w→+1m→Mastered)
- New Notion database: **Master Review Queue** — cross-stream index, sort by Stage or Next Review for any pre-interview triage
- This doc: the First Law, OneNote 3-section structure, blog criteria, CV review-not-rebuild, work task template, A6 habit+daily templates, interruption-tolerant blocks

## Connects to

`05-dsa-learning-loop.md` (DSA content + Stage field), `04-system-design-learning-system.md` (Heptabase cards, pointed to by Review Queue rows), `06-weekly-review-and-habits.md` (weekly ritual, habit grid — now with triggers), `knowledge-base/00-work-log-inbox.md` (the router OneNote feeds into), `03-cv-defense-workbook.md` (CV refresh target).
