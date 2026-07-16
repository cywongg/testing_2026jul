# C++ & Memory Management

*Your biggest gap vs the Cubist JD ("fluency with C++"). Learn through the order book project.*

## Core concepts
- RAII — the single most important C++ idea; ties to ownership
- Smart pointers: `unique_ptr` (default), `shared_ptr` (cost: atomic refcount), `weak_ptr` (break cycles)
- Move semantics, rvalue references, rule of zero/five
- Stack vs heap; object lifetime; dangling references
- STL containers and their memory layout: `vector` (contiguous, cache-friendly) vs `list` (pointer-chasing) vs `map` (RB-tree) vs `unordered_map` (hash, bucket allocation)
- Iterator invalidation rules
- `const` correctness, references vs pointers
- Templates basics; `auto`; lambdas and captures
- Undefined behavior classics: out-of-bounds, use-after-free, signed overflow, data races
- Compilation model: headers, translation units, linking; `-O2`, debug vs release

## Interview questions
1. What is RAII? Give an example beyond memory (file handles, locks).
2. `unique_ptr` vs `shared_ptr` — costs and when each is wrong.
3. What happens when a `vector` grows? Why is `reserve` a performance tool?
4. Why is `std::map` slower than `std::unordered_map` for lookup but sometimes still chosen? (ordering! — order books need it)
5. What is move semantics? What does `std::move` actually do?
6. Spot the bug: returning a reference to a local; iterator invalidated by `push_back`.
7. How does virtual dispatch work? What's the cost?

## Your work-experience examples
- Be honest: "Production work is Java/C#; I built a C++ limit order book to close the gap" — then *demonstrate depth* on the project. Interviewers respect this framing if the depth is real.
- Bridge from C#: you already know GC-managed references, `IDisposable`/`using` (≈ RAII), value vs reference types — map these explicitly.
- C coursework: pointers, manual memory — the foundation exists.

## Common follow-ups
- "In your order book, why `std::map` for price levels?" (ordered iteration for best bid/ask, O(log n) — then discuss array-indexed alternatives)
- "Where do allocations happen on your hot path? Could you remove them?" (object pools, `reserve`, intrusive lists)
- "How did you test for memory errors?" (ASan/valgrind — actually run them so you can say so)

## Missing knowledge to refresh
- [ ] Move semantics — write examples until automatic
- [ ] `unordered_map` internals (buckets, load factor, rehash)
- [ ] ASan/UBSan usage — run on your project
- [ ] What the compiler does: inlining, `-O2` effects (godbolt.org 30 mins)
- [ ] `string_view`, `span` — cheap non-owning views (modern idiom interviewers like)

## Notes template
```
### Concept:
C++ mechanics:
C#/Java equivalent (my anchor):
Where it appears in my order book:
Gotcha/UB risk:
```
