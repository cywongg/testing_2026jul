# DSA Learning System — Operating Manual

One page to run the whole thing. Organized by *when you do it*: setup once → daily loop → weekly review → sessions. Reference rules at the end.

```
DAILY:   SOLVE (25) ──► LOG (10) ──► [REBUILD (10) from yesterday's queue]
WEEKLY:  review ritual (30) — promote insights, clear queue, drill classification
```

---

## 0. Setup (one-time, ~1 hr)

**Tool jobs — one tool, one job:**

| Tool | Its ONLY job |
|---|---|
| Notion DS&A database | Problem ledger / 錯題集 — one row per problem, forever |
| Heptabase | ~15 pattern cards + your decision framework whiteboard. Nothing per-problem |
| Paper | Thinking workspace. Photo → Notion row → recycle |
| Apple Notes | ❌ Retired |

**Checklist:**
- [x] ~~Add 3 fields to the Notion DB~~ **Done**: Status (Failed/Shaky/Solid) · Pitfall · Aha.
- [x] ~~Create the 錯題集 view~~ **Done**: table view "錯題集", filtered Status ≠ Solid, sorted by WRD. Your daily REBUILD queue = this view, top rows.
- [x] ~~Create Syntax Traps page~~ **Done**: "⚠️ Syntax Traps" under DS&A Draft, with starter examples in Q→A format. Rule of thumb: flat lists → Notion; thinking-maps → Heptabase.
- [x] **Example row created**: "EXAMPLE — Longest Substring Without Repeating" shows the whole format — read it once, then delete it.
- [ ] Set up the 3 Loop-app timers with these exact names (the name IS the instruction):
  1. **SOLVE 25:00** — "search DB → pseudocode on paper → say complexity → stress-test edges → code"
  2. **LOG 10:00** — "compare solution → Q&A pitfall/aha → photo paper → set Status + WRD"
  3. **REBUILD 10:00** — "open 錯題集 view → redo due rows from memory, out loud"
  One daily anchor ("after dinner, at desk = SOLVE"). Minimum viable day = SOLVE + LOG (35 min).

**How Q&A works in Notion (since text fields have no toggles):** two levels. The **Pitfall/Aha properties** hold ONE compressed line each — `Q: … → A: …` — scannable in the table view. The **row's page body** holds the full self-test: each question as a *toggle block* (`/toggle`, question in the header, answer inside), so rereading the page = cover-and-check self-testing. The example row demonstrates both.

---

## 1. Daily loop

**One block, same anchor time every day, 45 min. Don't decide what to do — open the 錯題集 view and let it decide:**

```
Open 錯題集 (2 min) — what's due today?
│
├─ A Failed item, or 3+ items due  →  REVIEW DAY
│     clear the queue; zero new problems; done when queue is done
│
├─ 1–2 light items due             →  MIXED DAY
│     rebuild them (10–15 min) → new problem with the rest
│
├─ Nothing due                     →  NEW DAY
│     SOLVE 25 + LOG 10
│
└─ DSA session tonight/tomorrow?   →  PREP DAY
      session prep REPLACES the new problem: attempt one problem
      of the session's topic cold (20 min) + write 3 questions to bring.
      Queue items still come first if due.
```

Budget: 45 min full day, 35 min minimum viable day (skip only the new problem, never the queue). The mix flexes; the block doesn't. If this still overflows regularly, you're taking in too many new problems — the queue is the throttle.

### SOLVE (25 min, timer on)
1. **Search the DB by problem name first** (5 sec). Row exists → don't read it; attempt cold anyway. No row → create it (name + pattern guess).
2. Idea + pseudocode on paper. No code yet. **State the complexity out loud before coding.**
3. **Stress-test your own logic** (~5 min): smallest case, empty, duplicates, extremes, one tricky trace. (This is where the learning happens.)
4. Code it.

**Aha mid-solve?** Capture it the moment it appears — scribble it on the paper right where you are (≤30 sec, don't break flow longer than that). LOG is where you *compress and file* it, not the only permitted time to write it. Insight decays in minutes; capture beats ceremony.

**Can't solve at all?** Normal, and still productive (failed attempt + feedback beats passive reading — "errorful learning"). Branch: write down what you DID try → study the solution *actively*: for every step ask "why this step? what breaks without it?" → same-day rebuild from blank editor. Row gets Status = Failed. Failed rows are your most valuable rows.

### LOG (10 min, timer on)
5. Compare with the solution actively: *where did my logic break, what case did I miss?*
6. Fill the row:
   - **Status:** Failed / Shaky / Solid
   - **Pitfall & Aha — always in Q&A form:** "Q: why did my window shrink too early? → A: I mutated before checking the invariant." (A statement is something to re-read; a question is a self-test. Re-reading is the weakest study method known.)
   - **If you grilled AI:** distill on paper first if you like (that's the encoding act), then COMPRESS — not copy — to 1–2 Q&A lines in Aha. Compression is a second mini-rep; verbatim transcription is duplication. Close the chat; never hoard transcripts.
   - **Syntax slip discovered?** Log it to the Syntax Traps page NOW — slips are facts, n=1 is enough, no waiting for weekly review.
   - **Pattern insight burning?** You may write it to the Heptabase pattern card during LOG — but tag it 🌱 (candidate, n=1). Weekly review confirms or kills it.
   - **Photo the paper** → Files & media → recycle the paper. (Paper = think, typed line = index, photo = archive. This solves "where's my old analysis?" — one search by problem name.)
   - **Set WRD:** Failed → +1 day · Shaky → +3 days · Solid → +2 weeks.

### REBUILD (10 min default — see overflow rules)
7. Open the 錯題集 view (sorted by WRD = today's queue, top rows). For each: blank editor, rebuild from memory, out loud. Passed → upgrade Status, extend WRD. Failed → back to +1 day. Some problems take 3 cycles; that's the system working.

**Overflow rules — "queue before new":**
- A rebuild running past ~10 min = failed retrieval, not a slow rebuild. Stop *retrieving* — but never skip the feedback: **5 min of gap diagnosis** before moving on. Name which step vanished: forgot the insight → reread your own Aha + self-explain; never understood → full active study ("why this step? what breaks without it?"); syntax blank → traps page. Update the row's Q&A to target that exact gap, mark Failed, WRD +1d. (Failed retrieval + immediate feedback is when memory is most modifiable — grinding blank is what's low-yield, not the reviewing.)
- A **Failed** row due for redo ≈ a full solve → let it BE today's SOLVE block. Don't stack a new problem on top.
- Queue chronically overflowing = you're adding new problems faster than you consolidate. Throttle intake; a zero-new-problem day spent clearing the queue is progress, not slippage. Interviews reward recall, not exposure count.

---

## 2. Weekly review (30 min, fixed slot — e.g. Sunday)

1. **Promote & confirm** (15 min): scan the week's rows and all 🌱 candidates on pattern cards.
   - Un-promoted insight passing the test *"would this help on a problem I've never seen?"* → move up to its pattern card
   - 🌱 candidates: does a second problem support it? Confirmed → remove tag. Contradicted → fix or delete. (Guards cards against n=1 generalizations.)
   - Problem-specific → stays in the row
   Promotion IS studying (elaborative review), not admin.
2. **Classification drill** (10 min): 8–10 random problem titles (old + new). 30 seconds each: name the pattern + the giveaway cue. Don't solve. This trains *recognition*, which is what fails under interview pressure. Every miss = a bug in your decision framework → add the missing cue to the tree. A framework that never changes isn't being tested.
3. **Queue hygiene** (5 min): clear overdue WRDs, check the 錯題集 view count is trending down.

---

## 3. Topic sessions (presenter + practice)

- Treating the session as a self-exam = the *pre-testing effect*. Keep it.
- **Cap: ONE new topic per session, absorbed properly.** Use leftover time to re-test OLD topics under exam conditions. Coverage feels productive; retention comes from reps. An 80%-retained topic beats three 20% ones.
- Session problems enter the same daily pipeline — the session is just step SOLVE; LOG and REBUILD must still happen or the session evaporates.
- **Share your summary both ways:** classmates (protégé effect — teaching is the strongest consolidation; their questions expose your gaps free) AND instructor for async credits. Cap polishing at 15 min — the learning happened when you wrote it.

---

## 4. Reference rules

**The three layers (where does any insight live?)**

| Test result | Layer | Home |
|---|---|---|
| Helps on problems I've never seen | Pattern | Heptabase card (🌱 if n=1, confirm weekly) |
| About MY wrong turn on THIS problem | Problem | Notion row |
| Syntax/API slip, not conceptual | Language | Syntax Traps page in Notion (log immediately) |

**Pattern card format (Heptabase):** definition → when it works → **when it breaks** ("sliding window fails when negatives break monotonicity") → 2–3 self-test questions at the bottom.

**General background info (e.g. "everything about heaps"):** that's a *concept card* in Heptabase — same home as pattern cards, one card per data structure (Heap, Hash Map, Trie...). Structure: what it is → operations + complexities → when to reach for it → when it breaks → self-test Qs. It passes the "helps on unseen problems" test, so it lives at the pattern layer and grows the same way: supplement it whenever a problem teaches you something new about heaps (🌱 if from one problem), confirm weekly. Language-specific heap syntax (`heapq` quirks) still goes to Syntax Traps, not the concept card — the card stays language-agnostic.

**Syntax Traps cadence — no daily review, no links.** It maintains itself: you touch it when logging a new slip, skim it 2 min during weekly review, and read it fully the night before any interview or mock. That's enough — syntax is fast-decaying but also fast-refreshing knowledge; the pre-interview skim is where its value concentrates. And deliberately NO links to problems or Heptabase: it's a flat checklist, and linking would add filing friction with zero retrieval benefit. Not everything deserves to be in the graph.

**"How does X fail?" means both:** (a) runtime failure — right choice, breaks in operation: what happens / how detected / how recovered; (b) choice failure — what requirement change makes X the wrong pick. For DSA: "when does this pattern break?"

**Why the old schedule didn't stick:** six chained micro-timers = six decision points per problem; one interruption breaks the chain → feels like failure → habit dies. Three blocks, one anchor, small minimum viable day.

**Handwriting vs digital, settled:** think on paper (generation + drawing effects), keep in pixels (searchable). Bridge = typed 1–2 line distillation + photo. Never retype working.

**Why you "don't remember what's in Heptabase":** storage isn't retrieval. Memory comes from scheduled pulling-out (REBUILD + weekly drill), not from filing. Fewer cards, actually reviewed.

---

## Connects to

- `knowledge-base/09-algorithms-and-ds.md` — the 40-problem quant-flavored list feeds the DB; alternate C++/Python per the 4-week plan.
- `04-system-design-learning-system.md` — same science, same weekly slot; SD cards live beside DSA pattern cards in Heptabase.
- 4-week plan — the daily "1 timed algo problem" = SOLVE + LOG.
