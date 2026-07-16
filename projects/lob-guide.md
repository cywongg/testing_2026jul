# Limit Order Book — The One Guide

Everything for this project in one document: story → setup → architecture → C++ background → build phases with checkpoints. Diagrams: `diagrams/order-book-example.svg` (concrete numbers), `diagrams/order-book-architecture.svg` (components).

> **Q&A — "why is it called lob?"** LOB = **L**imit **O**rder **B**ook, the standard industry acronym. A limit order = "buy/sell at this price or better"; the book = where unfilled ones wait.

*Q&A convention: your questions get answered in `> **Q&A**` blocks right where the concept lives. Before interviews, search this file for "Q&A" — your own past confusions predict interviewer questions.*

---

# Part 1 — The story (read first, no C++)

### Scene 1 — What problem does an order book solve?
An exchange is a matchmaker. Thousands of people say "I'll buy 100 shares, but only at $10.03 or less" or "I'll sell 50, but only at $10.05 or more." Most can't trade *right now* — buyer's max is below seller's min. So the exchange keeps them on a **waiting list, organized by price**. That waiting list IS the order book.

> **Background — the ladder.** Picture a fish market with price signs on poles. Sellers queue under "sell @ 10.05", "sell @ 10.06"; buyers under "buy @ 10.03", "buy @ 10.02". Each pole = one **price level**. The queue under a pole = orders at that price, in arrival order. The gap where nobody stands (10.03–10.05) = the **spread**.

### Scene 2 — A passive order arrives (nothing matches)
Order #8 arrives: "buy 60 @ 10.02." Cheapest seller wants 10.05 — no deal. #8 walks to the 10.02 pole and stands at the **back of the queue** (behind #5, who came earlier). The book replies: **Ack** ("received, resting").

> **Background — price-time priority.** Two rules decide who trades first: better price wins; at the same price, earlier arrival wins. The entire data-structure design exists to answer "who's next?" under these two rules, fast.

### Scene 3 — An aggressive order arrives (it matches!)
Order #12 arrives: "buy 40 @ 10.05." The cheapest seller (#7, sell 50 @ 10.05) is willing. They trade instantly: 40 @ 10.05. #7 **partially fills** — keeps 10 resting AND keeps his front-of-queue spot (partial fills don't lose time priority). #12 got everything and never enters the book. **Fill** events emitted for both sides.

> **Background — matching walks the ladder.** If #12 wanted 100 @ 10.06: fill #7's 50, then #9's 30 (same pole, next in queue), then climb to 10.06 for 20 of #3's 100 — stopping when quantity is done or remaining sellers ask more than the limit. Leftover quantity joins the book as a new resting order.

### Scene 4 — Someone cancels
"Cancel order #8." That message contains *only the id* — which pole is #8 under? Which side? Searching every queue is too slow: cancels are ~90% of real market traffic. Solution: a **register** (hash map): #8 → buy side, pole 10.02, second in queue. One lookup, walk straight there, remove. **Cancel** confirmation emitted.

### Scene 5 — The outside world listens
Nobody watches the book's insides. After each input, the book hands back a list of what happened — Ack, Fill(s), Cancel, or Reject. Downstream systems (positions, market data, trader screens) consume these. **Input event in → state change → output events out.** That's the whole machine.

---

# Part 2 — Architecture

Single-threaded core, event-in/event-out. This is deliberately how real matching engines work per instrument — determinism, no locks on the hot path. Being able to *say that* is worth more than any feature.

**The flow:** input events (`NewOrder`, `Cancel`) → `OrderBook` updates internal state → returns output events (`Ack`, `Fill`, `Cancel`, `Reject`) as `std::vector<Event>`.

**Inside the book, four pieces of state:**

1. **Bids** — `std::map<Price, Level, std::greater<>>`: buy orders grouped by price, *highest first* (`std::greater<>` = descending keys).
2. **Asks** — `std::map<Price, Level>`: sell orders, *lowest first* (default ascending).
3. **Level** — what each price maps to: `{ total_qty, std::list<Order> }`. The list is a FIFO queue: same-price orders fill in arrival order. Price order (maps) + arrival order (lists) = **price-time priority**.
   > **Q&A — "what does Level mean?"** One row of the price ladder: all orders resting at one price, queued by arrival. Level 10.02 = [#5 buy 200, #8 buy 60]. Exists only while orders sit there; last order leaves → row deleted.
4. **Order ID index** — `std::unordered_map<OrderId, OrderRef>`: id → order location, for O(1) cancel.

So: maps answer "what's the best price?", lists answer "who's first at that price?", the hash map answers "where is order #12345?".

> **Q&A — "I don't understand the four pieces."** Fish-market translation: the two maps = the rows of price poles, kept sorted; a Level = the queue under one pole; the id index = a register at the entrance recording where each person stands, so "cancel #8" needs no search. Four things, nothing else.
>
> **Q&A — "why does a map answer 'what's the best price?'"** A `std::map` keeps keys **sorted at all times** (= `TreeMap`). Bids stored highest-first → best bid is literally the *first entry*: `bids_.begin()`, no searching. Asks lowest-first → same. That's why we pay O(log n) for a sorted map instead of a `HashMap`: hash maps store keys in *no order*, so "highest price" = scan every key, O(n), on every tick.

**Components (files):**

| File | Responsibility |
|---|---|
| `types.hpp` | `Price` (int64 ticks), `Qty`, `OrderId`, `Side` enum, `Event` structs |
| `order.hpp` | `Order` struct — plain data, no behavior |
| `order_book.hpp/.cpp` | The book: add / cancel / match; owns all state |
| `main.cpp` | Tiny demo driver |
| `tests/` | GoogleTest |
| `bench/` | google/benchmark (Phase 5) |

**Design decisions (memorize the "why" — these ARE the interview):**

1. **Price as `int64_t` ticks, never `double`.** Floats can't represent 0.1 exactly; comparing them as map keys is a correctness bug. Real systems use integer ticks.
   > **Q&A — "can int64_t represent a non-integer?"** No, it's a pure 64-bit integer. We *encode* decimals as ticks: tick size $0.01 → $105.37 stored as `10537`. Exact comparisons, exact math. `double` stores 0.1 as ≈0.10000000000000000555 — two "equal" prices may not compare equal, corrupting a map key. Java analogue: money uses `BigDecimal`/long cents, never `double`.
2. **`std::map` for price levels, not `unordered_map`.** You need *ordered* traversal: best bid = first key; matching walks levels in price order. Log(n) is the price of order.
3. **`std::list` for FIFO within a level.** Its iterators stay valid as other elements come and go — so the cancel index doesn't break. A `vector` reallocates and invalidates everything.
   > **Q&A — "what does 'reallocates and invalidates' mean?"** A `vector` stores elements in ONE contiguous block, like eggs in a carton. When full, `push_back` allocates a *bigger carton elsewhere*, copies all eggs over, frees the old one. Saved pointers/iterators still point at the OLD freed carton — use-after-free, undefined behavior. Our cancel index saves "where each order sits," so positions must never move → `std::list`, where each element is its own node that never relocates. Java hides this: `ArrayList` also copies internally, but you hold object references, not memory positions.
4. **`unordered_map<OrderId, {Side, Price, list::iterator}>`** — cancel without searching: O(1) find, O(1) unlink.
   > **Q&A — "why does cancel need the hash map when the order already sits in a level?"** The cancel message carries ONLY the id — no price, no side. Without the index you'd scan every level's queue: O(n), and cancels are ~90%+ of market traffic. The hash map is a phone book: id → (side, price, exact list node), O(1). Java framing: `TreeMap<Price, LinkedList<Order>>` plus only an id in hand → you need a side `HashMap<OrderId, NodeRef>`.
5. **Events out, not prints.** The book returns `std::vector<Event>`; callers decide what to do. Separation of concerns + testability.
   > **Q&A — "what's `std::vector<Event>`?"** Read as Java `ArrayList<Event>`: a resizable list of `Event` objects. `Event` is a small struct we define — e.g. `{ type: Fill, order_id: 7, price: 10500, qty: 40 }`. One incoming order can cause several things (two fills + an ack), so the book returns a *list*. The `<...>` = template parameter, same idea as Java generics.
6. **Matching happens on entry.** Aggressive order crosses the spread → walk opposite levels, fill FIFO, stop when price no longer crosses or qty exhausted; remainder rests (limit) or dies (IOC/market).
   > **Q&A — worked example (you solved this).** Buy 40 @ 10.05 vs ask level 10.05 = [#7 sell 50, #9 sell 30]: incoming order **fully fills**, never enters the book; #7 **partially fills** (40/50), keeps 10 resting AND front-of-queue spot. After: 10.05 = [#7 sell 10, #9 sell 30]. Two Fill events. Bids untouched.

**Complexities to know cold:** add resting O(log n); cancel O(1) amortized (O(log n) if the level empties); best bid/ask O(1) (`begin()`); match O(levels walked + fills).

---

# Part 3 — C++ for a Java/C# person

## The 10 mental shifts

| # | Java/C# habit | C++ reality |
|---|---|---|
| 1 | Everything is a reference; `new` everywhere | **Value semantics by default.** `Order o2 = o1;` COPIES the object. Stack unless you ask otherwise. |
| 2 | GC frees memory | **RAII**: destructor runs deterministically at scope exit. Like C# `using`/`IDisposable`, but automatic and universal. |
| 3 | `new Order(...)` | Almost never `new`. Stack: `Order o{...};` Heap when needed: `auto p = std::make_unique<Order>(...)`. |
| 4 | Passing objects is cheap | Pass by value = copy. Use `const Order&` (read-only ref) for anything non-trivial. 80% of daily C++. |
| 5 | One file per class | **Headers (.hpp) declare, .cpp defines.** `#include` textually pastes; `#pragma once` prevents double-paste. |
| 6 | Virtual by default | Methods non-virtual unless marked. No inheritance needed in this project. |
| 7 | `NullPointerException` at runtime | **Undefined behavior**: out-of-bounds / use-after-free may silently "work." Sanitizers ON from day 1. |
| 8 | `HashMap`, `TreeMap`, `ArrayList`, `LinkedList` | `unordered_map`, `map`, `vector`, `list` — same big-O; know memory layout (vector contiguous = fast; list/map = pointer-chasing). |
| 9 | Iterators are safe-ish | **Iterator invalidation is on you.** `vector::push_back` may invalidate everything; `list`/`map` iterators survive unrelated changes. |
| 10 | One compiler flavor | Flags matter: `-O0 -g` (debug) vs `-O2` (release, 10–50x faster). Benchmarks in debug mode are meaningless. |

> **Q&A — "why sometimes .hpp, sometimes .cpp?"** The `.hpp` (header) is the *table of contents*: class shape, method signatures — like a Java interface. The `.cpp` holds the *chapters*: method bodies. C++ compiles each `.cpp` separately; code using `OrderBook` only needs the header, and the linker connects calls to compiled bodies afterward. Rule of thumb: pure-data structs (`types.hpp`, `order.hpp`) = header-only; classes with real logic (`OrderBook`) = `.hpp` + `.cpp`.

## Container translation table (pin this)

| C++ | Java | Python | What it is | We use it for |
|---|---|---|---|---|
| `std::map` | `TreeMap` | `sortedcontainers.SortedDict` | Sorted key→value (red-black tree); O(log n); keys iterable in order | Bids/asks — best price = first key |
| `std::unordered_map` | `HashMap` | `dict` | Hash table; O(1) average; no ordering | Order-id → location for O(1) cancel |
| `std::vector` | `ArrayList` | `list` | Dynamic contiguous array; fast append/scan; growth moves elements → invalidation | Returning events; default container |
| `std::list` | `LinkedList` | (`deque`-ish) | Doubly linked list; O(1) insert/erase at known position; stable iterators | FIFO queue in each price level |

**Syntax you'll meet immediately:** `auto` (≈ C# `var`), `struct` (class, everything public — fine for data), `enum class Side { Buy, Sell }`, `const` methods (`Price best_bid() const;`), brace init `Order o{1, Side::Buy, 10500, 100};`, lambdas `[](const Order& o){ return o.qty > 0; }` (≈ `o => o.qty > 0`), `std::optional<Price>` (≈ C# `Price?` — book may be empty; beats magic values like -1).

---

# Part 4 — Setup (macOS, ~30 min)

```bash
xcode-select --install          # Apple clang compiler
brew install cmake              # build system generator
```

**IDE:** **CLion** (recommended — free for non-commercial; feels like IntelliJ/Rider) or VS Code + "clangd" + "CMake Tools" extensions.

**Repo skeleton:**
```
lob/
├── CMakeLists.txt
├── src/types.hpp  src/order.hpp  src/order_book.hpp  src/order_book.cpp  src/main.cpp
└── tests/test_order_book.cpp
```

**Starter `CMakeLists.txt`:**
```cmake
cmake_minimum_required(VERSION 3.20)
project(lob CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(lob_core src/order_book.cpp)
target_include_directories(lob_core PUBLIC src)
# Sanitizers on for Debug builds — day-1 habit
target_compile_options(lob_core PUBLIC $<$<CONFIG:Debug>:-fsanitize=address,undefined -g>)
target_link_options(lob_core PUBLIC $<$<CONFIG:Debug>:-fsanitize=address,undefined>)

add_executable(lob_demo src/main.cpp)
target_link_libraries(lob_demo lob_core)

include(FetchContent)
FetchContent_Declare(googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip)
FetchContent_MakeAvailable(googletest)
enable_testing()
add_executable(lob_tests tests/test_order_book.cpp)
target_link_libraries(lob_tests lob_core gtest_main)
include(GoogleTest)
gtest_discover_tests(lob_tests)
```

**Build & run:**
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/lob_demo
ctest --test-dir build
```

---

# Part 5 — Build phases (story → code, in order)

Do these strictly in order. Each phase: **Build → Background to study as you hit it → Explain-it checkpoint** (come tell me, out loud; I grill you before you move on). Commit after every phase with a real message.

### Phase 0 — Setup (30 min)
Part 4 above: install, create repo, commit skeleton + CMakeLists ("chore: project skeleton"). Verify `cmake --build build` succeeds on an empty main.

### Phase 1 — Types (Scene 1 → code, ~2 hrs)
**Build:** `types.hpp`: `using Price = std::int64_t; using Qty = std::int64_t; using OrderId = std::uint64_t; enum class Side { Buy, Sell };` plus `Event` struct. `order.hpp`: `struct Order { OrderId id; Side side; Price price; Qty qty; };`
**Background:** integer ticks (decision #1), `enum class`, headers vs cpp, `#pragma once`.
**Checkpoint:** why `int64_t` for price? Why is `Order` a struct with no methods?

### Phase 2 — Book skeleton (Scenes 1–2 structure, ~2 hrs)
**Build:** `order_book.hpp` with interface + private state (the four pieces from Part 2):
```cpp
class OrderBook {
public:
    std::vector<Event> add_order(const Order& order);
    bool cancel_order(OrderId id);
    std::optional<Price> best_bid() const;
    std::optional<Price> best_ask() const;
private:
    std::map<Price, Level, std::greater<>> bids_;
    std::map<Price, Level> asks_;
    std::unordered_map<OrderId, OrderRef> orders_;
};
```
Define `Level` and `OrderRef` structs. Compile (bodies can be stubs). Reading compiler errors is a skill — paste confusing ones to me.
**Background:** the container table, `std::greater<>`, `std::optional`.
**Checkpoint:** narrate what each of the four members is for, in fish-market AND C++ terms.

### Phase 3 — Resting orders + Ack (Scene 2, ~3 hrs)
**Build:** `add_order` without matching: find-or-create the level, append to its list, record in the id index, emit Ack. Implement `best_bid/best_ask`. First GoogleTest: add order → best_bid correct. Run `ctest`.
**Background:** `const Order&` vs copy, `const` methods, map `operator[]` vs `find`, range-for.
**Checkpoint:** where do heap allocations happen in `add_order`? What's its complexity?

### Phase 4 — Cancel (Scene 4, ~3 hrs)
**Build:** `cancel_order`: hash-map lookup → unlink from list → erase empty level → erase index entry. Tests: cancel existing, cancel unknown id (Reject), cancel last order in level (level disappears).
**Background:** iterator invalidation rules (decision #3 Q&A), erasing from map while holding iterator.
**Checkpoint:** walk cancel end-to-end, every data structure touched. Why is it O(1) amortized but O(log n) when the level empties?

*Phases 0–4 = Milestones 1–2 in the 4-week plan. This is a great first-weekend target.*

### Phase 5 — Matching (Scene 3, ~6–8 hrs) — *plan: Milestone 3*
**Build:** matching in `add_order`: aggressive order walks opposite levels in price order, fills FIFO, partial fills keep priority, remainder rests (limit) or dies (market/IOC). Emit Fill events for both sides.
**Background:** walking a map in order, structured bindings, the worked example (decision #6 Q&A).
**Checkpoint:** the buy-100@10.06 scenario from Part 1, narrated fill by fill. Why can't the book ever be crossed (best bid ≥ best ask) after your code runs?

### Phase 6 — Test hardening (~5 hrs) — *plan: Milestone 4*
**Build:** full test suite (FIFO within level, partial fills, cancel-then-match, empty-book edges) + a fuzz test: 100k random ops, assert invariants (no crossed book, total_qty = sum of list, index consistent). Confirm ASan/UBSan clean.
**Checkpoint:** what bug classes do the sanitizers catch? Deliberately introduce a use-after-free and show ASan flagging it.

### Phase 7 — Benchmark & optimize (~6–8 hrs) — *plan: Milestone 5*
**Build:** google/benchmark for add/cancel/match ops/sec (realistic distributions), profile with `perf` (Linux) or Instruments (Mac), then ONE measured optimization (object pool / `reserve` / intrusive list). Record before/after in README.
**Checkpoint:** where did time actually go? Why did your optimization work at the hardware level? "How would you get another 10x?"

### Phase 8 (stretch) — Concurrency bridge (~6 hrs) — *plan: Milestone 6*
**Build:** SPSC ring-buffer queue feeding the single-threaded book from a producer thread.
**Checkpoint:** "Why NOT make the order book itself thread-safe?" — answer this well and you sound like you've been in the room.

---

**Total: ~35 hrs.** Interview one-liner when done: *"I built a C++ limit order book with price-time matching — X million adds/sec single-threaded; profiling showed allocation was the bottleneck so I added an object pool for a Y% gain; ASan/UBSan clean."*

**Working rhythm:** one phase at a time. After each, tell me the story of what you built in fish-market terms AND C++ terms — if you can do both, you own it.
