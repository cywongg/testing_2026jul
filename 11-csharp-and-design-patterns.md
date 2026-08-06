# C# — Design Patterns, Concurrency, Sockets

*For the internal Dev role JD. Three real gaps identified: OOP pattern vocabulary, C#-specific concurrency depth, socket/network programming. Everything else on that JD you already have.*

## Core concepts

**OOP design patterns (trading-shop favorites):**
- *Strategy* — interchangeable algorithms behind one interface (pricing strategies per product type — you already DO this, just haven't named it)
- *Factory / Abstract Factory* — decouple object creation from use (constructing the right pricer for a product type)
- *Observer* — C# `event`/`delegate` IS this pattern natively; market data pub-sub is observer by construction
- *Decorator* — wrap behavior without changing the wrapped object (logging/retry wrappers around a connector)
- *Repository* — abstract data access behind an interface (swap DB implementation without touching business logic)
- *Dependency Injection* — constructor-inject dependencies instead of `new`-ing them inline; enables testing, is the default in modern .NET
- SOLID principles — know all five by name and one sentence each; interviewers often ask "which SOLID principle does X violate"

**C# concurrency (the language-specific layer on top of `knowledge-base/01-concurrency.md`):**
- `Task` vs raw `Thread` — Task is higher-level, pooled, composable (`await`); Thread is the OS primitive underneath
- `async`/`await` — **not** "runs on a new thread." It's a compiler-generated state machine: the method returns control to its caller at each `await`, resumes later on a thread-pool thread. Async ≠ parallel; async = non-blocking.
- The classic async deadlock: blocking on `.Result`/`.Wait()` from a context with a captured `SynchronizationContext` — the continuation can't get back onto the thread that's now blocked waiting for it. `ConfigureAwait(false)` sidesteps it in library code.
- `lock` (syntactic sugar over `Monitor`), `Interlocked` (lock-free atomic ops for simple counters), `volatile` (visibility, not atomicity), `ConcurrentDictionary`/`ConcurrentQueue` (built-in thread-safe collections)
- Thread pool starvation — long-running sync work on pool threads starves other async continuations

**Sockets / networking (C# APIs, mapped onto `knowledge-base/04-linux-and-networking.md` concepts):**
- `TcpClient`/`TcpListener` — high-level wrappers; `Socket` class underneath for full control
- `UdpClient` — for market-data-style multicast (recall: UDP for data, TCP for order entry — same reasoning as before, now with the actual C# class names)
- Async socket patterns: old-style `Begin/End` (APM), `SocketAsyncEventArgs` (high-perf, avoids allocations per operation — relevant if asked about low-latency), modern `async`/`await` wrappers
- `NetworkStream`, buffering, partial reads (a `Read` call is not guaranteed to return a full message — must loop/frame messages yourself, exactly the kind of bug your connector-reliability work likely already fought)

## Interview questions

1. Explain `async`/`await` under the hood. Does `await` create a thread?
2. What's the classic async deadlock and how do you avoid it?
3. `lock` vs `Interlocked` vs `ConcurrentDictionary` — when does each apply?
4. Design a pricer factory for multiple product types — walk through the pattern.
5. Where does Observer show up in C# you didn't call "Observer"? (events/delegates)
6. TCP vs UDP for a market data feed — which, and what does the C# code look like?
7. A `Socket.Receive` returned fewer bytes than expected — why, and how do you handle it?
8. Which SOLID principle does [some code smell] violate?

## Your work-experience examples

- **Leverage certificate pricing (Europe→Asia):** candidate for Strategy/Factory framing — different products, different pricing logic behind one interface. Reframe this bullet with pattern vocabulary for this interview specifically.
- **Market data connector reliability:** this IS socket/networking work — reconnect logic, buffering, partial-message handling. Name the actual C# APIs you used.
- **Factor monitoring 5min→5s:** your concurrency story, C#-native this time — was it `Task.Parallel`? `Parallel.ForEach`? Thread pool? Reconstruct in C#-specific vocabulary (ties to the CV defense workbook's bullet #5 — same story, now doubly relevant).
- **RabbitMQ usage:** async message handling — good bridge into the async/await discussion.

## Common follow-ups

- "You said Strategy pattern — show me the interface." (have a mental sketch ready)
- "Why not just use `Thread` directly instead of `Task`?" (pooling, composability, `async` integration)
- "What happens if two threads hit your `lock` at once — walk through it."
- "Your connector reconnects on failure — is that logic itself thread-safe?"

## Missing knowledge to refresh

- [ ] Say all 5 SOLID principles from memory, one sentence each
- [ ] Draw the async/await state-machine explanation without notes
- [ ] Reconstruct the factor-monitoring story using C#-specific concurrency terms
- [ ] One socket code sketch: connect, send, receive-with-buffering, from memory

## Notes template

```
### Concept:
One-line definition:
C# API/keyword:
Where it appears in my SocGen work:
Follow-up I couldn't answer → answer:
```
