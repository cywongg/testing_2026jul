# System Design Learning System (evidence-based)

Goal: convert your weekly sessions into durable knowledge you can use in interviews AND at work — not a pile of pretty notes.

## The science, in one paragraph

Learning research is unambiguous about what works: **retrieval practice** (pulling knowledge out of your head beats re-reading it in, by a wide margin — the "testing effect"), **spacing** (reviews spread over days/weeks beat massed study), **elaboration** (connecting new ideas to what you know — your SocGen systems are gold here), **generation** (producing an answer before being shown it), and **dual coding** (verbal + visual representations together). And **transfer-appropriate processing**: you remember best in the format you practiced. System design interviews = talking while drawing on a whiteboard → your practice must be talking while drawing, not silently reading cards.

The main trap: **organizing feels like learning but isn't.** A beautiful Heptabase whiteboard produces fluency ("this looks familiar") not retention ("I can reproduce this"). Heptabase is where knowledge *lives*; learning happens in the retrieval reps.

## Verdict on your questions

**Heptabase — yes, good fit.** Whiteboard-first matches system design (spatial + visual), cards force atomic concepts, links build the connection web. Use it as your *library*, not your *gym*.

**Handwriting — yes, but targeted.** Don't hand-copy notes (slow, low return). Use paper for the two things it's uniquely good at: (1) **drawing architectures from memory** — the drawing effect is one of the strongest encoding boosts known, and it's literally the interview format; (2) **blank-page brain dumps** (retrieval practice). Digital for storage, paper for retrieval.

---

## The loop — per session (~2.5 hrs total per topic)

### 1. Before (20 min) — *generation*
Skim the deck. Write 3 questions you can't answer, of these shapes: "When would I choose X over Y?", "How does X fail?", "Where does X exist in systems I support?". Bring them.

### 2. During (90 min) — *elaboration*
Minimal notes — capture only: surprises, trade-offs, and answers to your 3 questions. Every concept, silently ask: *"where is this at SocGen?"* and jot one line. Ask at least one trade-off question aloud.

### 3. After, same evening (15 min) — *first retrieval*
**Paper, deck closed:** blank-page brain dump — write/draw everything you remember. Then open the deck, mark gaps in red. Red marks = what you'd have blanked on in an interview; they get priority.

### 4. Next day (30 min) — *encode into Heptabase*
Create the topic card using the cheat-sheet template below, IN YOUR OWN WORDS (copy-paste = zero encoding). Hand-draw the topic's core diagram once more, photo it into the card. Link the card to: related topic cards, your work-example card, and the relevant `knowledge-base/` file.

### 5. Spaced re-tests — *the actual learning*
- **+3 days:** blank paper, redraw the architecture + recite the trade-offs aloud, 10 min. Check card, mark gaps.
- **+1 week:** answer the card's "interview questions" section aloud, no peeking.
- **+1 month:** the topic appears inside a full mock design problem (below).
Track due dates in Heptabase (a "Review" whiteboard with date sections works; move cards left→right as you pass reps).

### 6. Monthly — *transfer*
One full 40-min mock design question with me, out loud, drawing as you go, using that month's topics. I play interviewer: requirements probing, "why not X?", scale changes mid-problem.

---

## The practice routine (your senior's structure, upgraded)

Keep the 4-step skeleton (requirements → high-level → deep dive → trade-offs). Upgrades, per the evidence:

1. **Time-box 35–40 min and speak aloud, always** — even alone. Silent design practice doesn't transfer to interviews.
2. **Draw by hand** on paper/tablet while talking. Photo the final diagram into Heptabase with a 3-line self-critique.
3. **Interleave:** don't do 4 URL-shorteners in a row. Rotate problem types (read-heavy, write-heavy, real-time, storage-heavy) so each rep forces *choosing* techniques, not repeating them.
4. **Self-grade with a rubric** after each rep: Did I quantify scale? Name ≥2 alternatives per component? State the failure modes? Tie back to requirements? Score /10, log it.
5. **Requirements numbers first:** always estimate QPS, storage, read/write ratio *before* drawing boxes. Quant shops love candidates who compute.

## Cheat-sheet card template (Heptabase, one card per topic)

```
# Topic: <e.g. Message Queues>
One-liner:
When to use / when NOT:
Key mechanisms: (3–5 bullets max)
Trade-offs: (X vs Y → decided by Z)
Failure modes & fixes:
MY work example: (1–2 lines, your systems)
Interview questions this topic answers:
Diagram: (photo of your hand drawing)
Review log: [date: pass/gap] ...
```

---

## Worked example — Week 7 (Message Queues, Streaming, Kafka)

What your card should look like after the loop:

```
# Topic: Message Queues & Streaming
One-liner: async buffer between producer and consumer — decouples, absorbs spikes.
When NOT: when the client needs the result now (sync request), or added latency/complexity isn't paid for.
Key mechanisms: ack → broker deletes; delivery guarantees (at-most-once / at-least-once / exactly-once);
  push (low latency, can overwhelm) vs pull (consumer controls load); DLQ for poison messages.
Trade-offs: queue vs stream → need replay/multiple consumers/ordering? → stream (Kafka: disk, partitions,
  consumer groups). At-least-once (default) → consumers MUST be idempotent. Exactly-once → complex, for money.
Failure modes: consumer dies mid-message → redelivery (hence idempotency); queue backlog grows → backpressure,
  alert on depth; duplicate processing → idempotency keys.
MY work example: RabbitMQ between trading microservices at SocGen — at-least-once + idempotent consumers;
  market data feeds are the streaming side (sequence numbers ≈ Kafka offsets, gap recovery ≈ replay).
Interview questions: "Design a notification system" (queue), "Design real-time analytics" (Kafka),
  "How do you handle a consumer crash mid-message?", "Exactly-once for order submission — how, and is it worth it?"
```

Notice the elaboration: you already run this topic in production. Your market-data gap-recovery work IS Kafka's replay concept. Cards that connect to your systems will survive; orphan cards die.

---

## Fit with the rest of your prep

- System design is gap **B5** (and Cubist may probe it lightly; the QRT senior role probes it hard). During the 4-week sprint, run steps 1–5 only (~2.5 hrs/topic/week — it fits inside the existing weekly budget). Monthly mocks start after the sprint.
- Cross-file each topic card to `knowledge-base/`: queues → `06-infrastructure-and-delivery.md` (RabbitMQ) and `03-trading-systems.md` (market data feeds).
- Session insights about *your own systems* also go to the work-log inbox routing (`knowledge-base/00-work-log-inbox.md`).
- Mock cadence with me: after each session's step 4, tell me the topic and I'll fire 5 interview questions at you cold — a 10-min rep that doubles as your +3-day retrieval if timed right.
```
