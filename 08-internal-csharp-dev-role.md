# Internal C# Dev Role — fit, prep, and how to approach it

*Internal "Development" opening, C#/.NET, front-office trading platform support. Same employer, different team.*

## Fit table

| JD requirement | Where you already have it |
|---|---|
| Solid C# | 4 years Java/C#/.NET at SocGen — direct |
| Front-office trading platform support | Leverage certificate pricing, factor monitoring |
| L1/L2 support + incident follow-up | Your whole current role |
| HK front-office proximity | Current desk |
| Stocks and derivatives products | Leverage certificates ARE derivatives |
| Asian markets specificities | Current coverage |
| OOP design + patterns | **Gap — vocabulary, not concept** |
| Multi-threading/concurrency | **Gap — C#-specific mechanics** |
| Network protocols / socket programming | **Gap — you've done the work (connector reliability), not named the APIs** |
| Trading algorithms/strategies dev | Pricing logic experience |

Three real gaps, all vocabulary/naming problems on top of things you've already built, not new domains. Detailed in `knowledge-base/11-csharp-and-design-patterns.md`.

## Prep plan — lightweight, not a redo of the 4-week grind

You already have a working system (DSA loop, Master Review Queue, knowledge-base template). This role doesn't need a new system — it needs four new rows fed through the existing one. Seeded in Master Review Queue under Stream = "C# Internal Role":

1. OOP design patterns (Strategy/Factory/Observer/Decorator/Repository/DI)
2. C# async/await internals + deadlock
3. Sockets/networking C# APIs
4. Factor monitoring story, C#-native retelling

Treat each like a DSA topic: blank recall first (can you explain it without notes?), check against `knowledge-base/11-csharp-and-design-patterns.md`, log the gap, let the Leitner stage schedule the re-test. No separate book, no new database — this was already answered: extend, don't rebuild.

Run this in parallel to the Cubist track, not instead of it — it's maybe 4-6 hours total across the four topics, most of which is renaming things you already know how to do.

## Before you write a word of code prep: the actual sequencing problem

You raised three things that are really one question — **in what order do the informal chat, telling your boss, and technical prep happen?** Here's the order that protects you on all sides:

**1. Prep enough to not waste the informal chat, but don't over-prepare first.**
You don't need to master async/await internals before an informal chat — you need to be able to talk credibly about what you've built and ask informed questions about their stack. A 30-60 minute skim of `knowledge-base/11-csharp-and-design-patterns.md` (just the Core Concepts section, not the drilling) is enough. Save the actual spaced-repetition grind for after you know the informal chat went well and there's a real formal process to prep for — no point deep-drilling for a role that turns out to be pre-filled.

**2. Do the informal chat with the team lead *before* telling your current boss.**
This is deliberate, not evasive: an informal chat is exploratory, doesn't commit you to anything, and its whole purpose is to find out if this is worth pursuing at all. Telling your boss before you know that is telling them about a maybe. Most internal-mobility norms (worth confirming against your company's actual policy — this varies) expect you to notify your current manager once you're seriously pursuing something, not the moment you're curious. "Seriously pursuing" starts after the informal chat gives you a real signal.

**3. Tell your current boss once you decide to move forward — before, not after, you formally apply.**
This is the actual hard line most internal-mobility policies do enforce: your manager finding out from a formal application notification (rather than from you) reads badly and can sour things regardless of outcome. Prep how you'll frame it — genuinely, as growth into a dev track, not as unhappiness with the current role — and prep that conversation with the same seriousness as the technical prep.

## Per-topic prep protocol (45 min each, run after the chat confirms it's worth it)

Same shape for all four queue topics:

| Step | Time | Do |
|---|---|---|
| 1. Blank page | 10 min | Write everything you know. No notes. Thin is fine — thin makes the diff informative |
| 2. Diff | 5 min | Open `knowledge-base/11-csharp-and-design-patterns.md`, mark the misses |
| 3. Misses → Q&A | 5 min | Into the Notion row body as questions, not statements |
| 4. Draw the hard mechanism | 15 min | One diagram, out loud. Your strongest encoding mode |
| 5. Stage it | 2 min | Clean → +1 Week. Struggled → +1 Day |
| 6. Attach a story | 8 min | Map it to work you've actually done. A pattern with no example of your own dies on the first follow-up question |

Four topics ≈ 3 hours total. That is the entire technical prep for a formal round.

**On format — keep `knowledge-base/` as markdown.** Toggles hide answers, which makes a page a self-test instead of re-reading. But these files are the *answer key*, opened only after a blank attempt — at that moment you're supposed to see the answers. Your self-test layer is already the Master Review Queue rows (title = prompt, body = answer). Color coding affects neither retention nor findability. Migrating 11 files feels like progress and isn't.

## Before requesting the chat — 40 minutes, none of it technical

1. **Check the internal portal** — is the req actually live? Best available signal on whether it's genuinely open, plus you get the real req text.
2. **90-second "what I do now"** — leverage certificate pricing, connector reliability, incident response. Say it out loud once.
3. **Three questions written down** (see below).
4. **The outreach message:**

> Hi [name] — I saw the Development opening on the team. I'm on [current team] doing front-office support for [products], and it looks close to work I've been doing. Before anything formal, would you have 20 minutes for an informal chat about what the role actually involves? Happy to work around your calendar.

Names the role, one line of context, explicitly *informal*, bounded time ask. The bounded ask is what makes it easy to say yes to.

## What to prepare to say in the informal chat

Goal of this chat: find out if the role is genuinely open (vs. already informally earmarked for someone) and make a credible first impression, not to interview yourself.

Questions to ask them (this is how you read whether it's genuinely open):
- "How's the search going so far — early days, or have you been at it a while?" (a team that's been searching for months and hasn't found fit reads very differently from one that just opened the req)
- "What does the team's current stack/architecture look like?" (signals whether they're evaluating candidates broadly or already have a shape in mind)
- "What would the first 3-6 months on this role actually involve?"
- Directly, near the end, if it feels natural: "Is this open to internal candidates broadly, or is there already someone in mind?" — a straight question, asked lightly, usually gets a straight (if hedged) answer.

Signals to watch for, not to ask about directly:
- Was this formally posted (portal) or did you hear about it word-of-mouth first? Formal posting = further along in a genuine open search. Word-of-mouth-only, no live posting = often means they already have someone.
- Vague vs. specific answers about timeline and headcount — vague usually means undecided (good, still open) or deliberately noncommittal (could mean already decided).
- Enthusiasm level responding to your background specifically vs. generic politeness.

What to say about yourself: lead with the trading-platform-adjacent work (leverage certificate pricing, connector reliability, incident response) — that's your strongest, most directly relevant material, and it doesn't require any of the C# vocabulary prep to tell well. The pattern-naming and async internals matter for a formal technical round, not this conversation.

## Connects to

`knowledge-base/11-csharp-and-design-patterns.md` (the three gap topics), Master Review Queue (Stream: C# Internal Role), `01-skills-gap-analysis.md` and `03-cv-defense-workbook.md` (same review-not-rebuild principle applies to this track).
