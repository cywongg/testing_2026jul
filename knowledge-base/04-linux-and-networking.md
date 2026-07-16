# Linux Internals & Networking

*L2/L3 support at a quant shop = diagnosing weird prod behavior from a shell prompt.*

## Core concepts
**Linux**
- Process model: fork/exec, signals, zombies; threads share address space
- Scheduling: CPU-bound vs IO-bound, nice, CPU affinity/pinning (latency-critical processes get pinned cores)
- Memory: virtual memory, page cache ("why is free memory low?" — it isn't), swap, OOM killer
- File descriptors, ulimits ("too many open files")
- Diagnostic toolkit: `top/htop`, `ps`, `strace`, `lsof`, `ss/netstat`, `dmesg`, `iostat`, `vmstat`, `perf`, `/proc/<pid>/`

**Networking**
- TCP: handshake, retransmission, Nagle (`TCP_NODELAY` — classic trading-systems flag), socket buffers, backpressure
- UDP: no delivery guarantee → market data needs sequence numbers + gap recovery
- Multicast: one sender, many receivers; IGMP joins; why exchanges use it
- DNS, TLS basics; latency sources: serialization, propagation, queuing, kernel/user transitions
- Kernel bypass (Solarflare/Onload, DPDK) — conversational level

## Interview questions
1. A process is at 100% CPU. Walk through your diagnosis.
2. A process is slow but CPU is idle. Now what? (IO wait, locks, network — `strace`, `iostat`, thread dumps)
3. "Too many open files" in logs — what happened and how do you fix it now vs permanently?
4. Why does the OOM killer exist? How do you find what it killed? (`dmesg`)
5. Why is Nagle's algorithm bad for trading order flow?
6. TCP vs UDP for market data vs order entry — why the split?
7. How would you check if a host is receiving a multicast feed? (`ss`, `tcpdump`, IGMP membership)

## Your work-experience examples
- K8s incident troubleshooting = Linux troubleshooting in containers (probes, OOMKills, DNS).
- Market data connector reliability likely involved socket/backpressure issues — reconstruct one concrete case.
- Nginx exposure: reverse proxying, connection limits.

## Common follow-ups
- "You said `strace` — what overhead does it add? When wouldn't you use it in prod?"
- "How do page cache and direct IO interact with a tick database?"
- "The feed handler drops packets every day at 9:30. Hypotheses?" (burst > socket buffer, CPU contention at open, NIC ring buffer)

## Missing knowledge to refresh
- [ ] `perf top` / flame graphs — do one profiling session on your order book
- [ ] Socket buffer tuning (`SO_RCVBUF`, netdev backlog) — the market-data-drop story
- [ ] Container-vs-host nuances: cgroups CPU throttling (K8s limits → mysterious latency)
- [ ] Read a `tcpdump`/Wireshark capture once — enough to speak about it

## Notes template
```
### Symptom:
Diagnosis sequence (tools, in order):
Root causes seen/plausible:
Fast fix vs permanent fix:
```
