# Concurrency & Multithreading

*Highest-leverage topic: your best resume story lives here, and quant shops probe it hard.*

## Core concepts
- Threads vs processes; context switching cost
- Race conditions, data races, critical sections
- Mutexes, read-write locks, semaphores, condition variables
- Atomics and the memory model (happens-before, acquire/release — conceptual level)
- Deadlock: 4 conditions, prevention (lock ordering), detection
- Thread pools, work queues, producer-consumer pattern
- Lock-free vs wait-free (concept + when it matters)
- Language specifics: Java (`synchronized`, `volatile`, `ConcurrentHashMap`, `CompletableFuture`), C++ (`std::thread`, `std::atomic`, `std::mutex`, `std::async`), Python (GIL — why threads don't help CPU-bound work; `multiprocessing`, `asyncio` for IO)
- False sharing and cache-line contention

## Interview questions
1. What's the difference between a mutex and an atomic? When would you choose each?
2. How does `ConcurrentHashMap` achieve better concurrency than `Hashtable`?
3. Explain the Python GIL. How do you parallelize CPU-bound Python?
4. Design a thread-safe producer-consumer queue.
5. What is a deadlock? How do you prevent one in a system with many locks?
6. What is false sharing and how do you detect/fix it?
7. You parallelized a job and it got *slower*. Why might that happen?

## Your work-experience examples
- **Factor monitoring, 5min → 5s (60x):** your flagship story. Nail the mechanics: What was serial before? How did you partition work (per-factor? per-underlying?)? Thread pool size and why? Shared state and how you protected it? Was 60x from parallelism alone (unlikely on <60 cores) or also from batching/caching/IO overlap? *Interviewers will do this math.*
- **Market data connector reliability:** concurrent feed handling, backpressure when consumers lag.
- **RabbitMQ usage:** producer-consumer across processes — the same pattern at system scale.

## Common follow-ups
- "You said thread pool — what happens if a task blocks on IO inside it?"
- "Was your speedup CPU-bound parallelism or something else?"
- "How did you verify correctness after parallelizing?" (determinism tests, invariant checks)
- "What happens under contention — did you measure lock wait time?"

## Missing knowledge to refresh
- [ ] C++ memory model vocabulary (acquire/release vs seq_cst) — conversational level
- [ ] How to *benchmark* concurrent code honestly (warmup, variance, coordinated omission)
- [ ] Lock-free SPSC/MPSC queue design (ring buffer + atomics) — quant favorite
- [ ] Java false-sharing story (`@Contended`) since your prod experience is JVM

## Notes template
```
### Concept:
One-line definition:
When it bites in production:
My example (real or exercise):
Follow-up I couldn't answer → answer:
```
