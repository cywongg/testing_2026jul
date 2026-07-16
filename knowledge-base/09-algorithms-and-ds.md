# Algorithms & Data Structures (Quant-Dev Flavored)

*Timed coding rounds. Bias toward the patterns quant shops actually ask.*

## Core concepts
- Complexity analysis — always state it unprompted
- Arrays/strings: two pointers, sliding window, prefix sums
- Hash maps: the default accelerator; know collision behavior
- Heaps/priority queues: top-K, streaming medians, order-book-adjacent problems
- Sorted structures: `std::map`/`TreeMap`/`SortedDict` — interval and as-of problems
- Stacks/queues: monotonic stack (next greater element — price patterns)
- Linked lists, binary search (on answers too), BFS/DFS, basic DP (knapsack — you shipped one!)
- Design-flavored: LRU cache, rate limiter, time-based key-value store, hit counter — *the quant-dev sweet spot*
- Bit manipulation basics; math: probability brainteasers sometimes appear (expected value, combinatorics)

## Interview questions (patterns to drill)
1. Design an LRU cache (hash map + doubly linked list) — top-3 most asked.
2. Time-based KV store: `set(key,val,ts)` / `get(key,ts)` returns value at ≤ ts (as-of semantics = quant data 101).
3. Sliding window maximum (monotonic deque) — "max price in last N ticks."
4. Merge K sorted streams (heap) — "consolidate K exchange feeds."
5. Top-K frequent / K largest (heap vs quickselect).
6. Best time to buy/sell stock I–III.
7. Design a rate limiter (token bucket) — also an infra interview question.
8. Implement/extend an order book: add, cancel, best bid/ask, match — your project makes this a home game.

## Your work-experience examples
- **Knapsack for stamp duty quarterly limits:** real DP in production. Be able to define states/transitions on a whiteboard and say why DP beat greedy here.
- **Order book project:** map + FIFO queues per price level; complexity of every operation.
- **Factor monitoring speedup:** algorithmic vs parallel wins — did complexity change or just constants?

## Common follow-ups
- "What's the complexity? Can you do better?"
- "Now make it thread-safe." (links to concurrency file — practice the combo)
- "What breaks at 10⁹ elements?" (memory, cache behavior, external algorithms)
- "Write a test for it." (they check engineering hygiene)

## Missing knowledge to refresh
- [ ] 40-problem drill list: 10 heap/sorted-container, 8 sliding window/two-pointer, 6 design (LRU, rate limiter, time-KV), 6 DP, 5 graph/BFS, 5 misc — alternate C++/Python
- [ ] Timed practice: 25 min/medium; verbalize while coding
- [ ] C++ interview toolkit fluency: `priority_queue`, `map::lower_bound`, `deque`, lambdas in `sort`
- [ ] Streaming median + reservoir sampling (quant favorites)

## Notes template
```
### Problem:
Pattern:
Key insight:
Complexity:
Mistake I made:
Redo date (spaced repetition):
```
