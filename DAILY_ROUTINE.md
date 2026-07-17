# Daily Routine — HK-based US Swing Trader (≤15 min/day)

**Principle:** Swing trading is decided off-hours, executed by pending orders. You never watch the market live, and you never touch this in your morning golden hour.

**Why this works from Hong Kong:** the US market runs 9:30pm–4:00am HKT (summer), so the market is *closed* all day HK time. At lunchtime you have last night's complete daily candles — you analyze a closed chart (no live-price emotion), place tonight's orders in advance with stops attached, and the market executes them while you sleep. Mornings and evenings stay untouched. This is the standard pro swing-trade process: analyze closed charts, act via pending orders.

---

## The one block: ~12:30–12:45pm HKT (lunch — market closed, data complete)

### 1. Scan — 5 min
- **Finviz (2 min):** open homepage → last session's sector heat map + index performance. One question: *did anything unusual happen overnight?* (sector rotating hard, index at a key level, VIX spiking). If yes, note it; if no, move on. Don't browse.
- **TradingView watchlists (3 min):** flip through in this order:
  1. `Asset Classes` (SPY, QQQ, IWM, DXY, TLT, GLD, USO, BTC) — big picture, weekly then daily
  2. `My Positions` — did anything hit stop/target territory? Has any thesis changed?
  3. `Watchlist` — did any setup trigger its entry condition?

### 2. Decide & place orders — 5 min
- For each triggered setup: check it against `knowledge/rules.md`. If it passes, size the position (see risk budget below), place **limit entry + stop loss + target** in IBKR. Done.
- No setup triggered → place nothing. Most days you place nothing. That is the routine working, not failing.
- Log any order placed in the trade log (1 line, 30 seconds).

### 3. Learn — 5 min
- **Recall (2 min):** open `knowledge/cards.md`, take today's due card, answer from memory *before* reading the answer.
- **Apply (3 min):** find that concept on one live chart and mark it up (e.g. card says "ETFs: buy pullback not breakout" → open XLE, mark where the pullback entry is).

Then close everything. No news feeds, no Twitter, no "one more chart."

---

## Weekend block: 45–60 min (replaces daily block on Saturday)

1. **Process the weekly video** (20 min): run `analyze_video.py`, then extract — don't take linear notes:
   - new decision rules → append to `knowledge/rules.md`
   - 2–3 Q&A cards (with chart screenshots) → append to `knowledge/cards.md`
2. **Trade review** (15 min): for each closed trade this week — did I follow my rules? Outcome vs plan? One lesson → `rules.md` if it's a new rule.
3. **Write the weekly plan** (15 min): copy `weekly/TEMPLATE.md` to `weekly/YYYY-MM-DD.md`. Start with last week's plan-vs-reality review, then market view, then run your Finviz screener (relative strength etc.), pick max 5 candidates, and write the exact entry condition for each *now*. During the week you only check "did it trigger?", never "should I like this stock?"
4. **Batch-convert handwritten notes** (10 min): type this week's rough notes into `rules.md` / `cards.md` in your own words. Weekly batching is fine — reconstructing from rough notes is itself recall practice, and the transcript is your backup. Just never let it slip past one week. Use the same setup names in `rules.md` as in iJournal's "Setup / Strategy" column so you can later check whether each rule actually works for you.

---

## Risk budget (pre-committed, so daily decisions are mechanical)

- Risk per trade: **max 1% of trading capital** (on 100k IBKR = 1,000 HKD from entry to stop).
- Max 3–4 open swing positions at once.
- Monthly savings (45k) goes: fixed ETF core first (automatic), fixed cash buffer, and only a defined slice to the trading account. Trading capital grows on schedule, not on excitement.

---

## What you never do

- Check the market in the morning or at night. Your positions have stops; nothing needs you outside the lunch block.
- Enter a trade that isn't on the pre-built watchlist with a pre-written entry condition.
- Re-read transcripts passively. Cards + application only.
- Judge a week by P&L. Judge it by: *did I follow the routine and the rules?* (P&L on a 1-week horizon is noise; rule-following is the only thing you control.)
