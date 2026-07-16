# Trading Systems & Market Microstructure

*Where you convert 4 years of SocGen experience into interview currency.*

## Core concepts
- Order lifecycle: signal → OMS → risk checks → exchange gateway → ack/fill/reject → position update
- Order types: market, limit, IOC, FOK, stop; time-in-force
- Matching engine: price-time priority, order book levels (L1/L2/L3)
- Market data: snapshots vs incremental feeds, sequence numbers, gap recovery, conflation
- Protocols: FIX (order entry, tag/value basics), ITCH/OUCH (know what they are), multicast for market data
- Market making vs systematic/stat-arb vs HFT — different latency budgets and infra
- Greeks and derivatives pricing (your home turf): delta/gamma/vega, why market makers monitor them in real time
- Corporate actions and their system impact (you did this: dividend point indices)
- Risk checks: fat finger, position limits, kill switches
- Research vs production stack: backtesting, simulation, paper trading, deployment of signals

## Interview questions
1. Walk me through what happens from "strategy wants to buy" to "fill confirmed."
2. Your market data feed gaps a sequence number. What does the system do?
3. Why UDP multicast for market data but TCP for order entry?
4. What's the difference between L1, L2, L3 market data?
5. How would you detect that pricing feeds are stale before the traders do?
6. A PM says "my orders aren't going out" at market open. Triage out loud.
7. What is price-time priority? What data structure supports it? (→ your order book project)

## Your work-experience examples
- **Market making support:** real-time trading, market parameter and issuance systems — describe the architecture you supported (services, data flows, failure modes).
- **Market data connectors:** pricing feeds, Greeks delivery — reliability work maps directly to Q5 above.
- **Leverage certificate pricing (Europe → Asia):** cross-market rollout: trading calendars, currencies, dividend point indices, corporate actions. Great "expanded a framework" story.
- **Grafana on order execution engine:** you already monitor an execution system — say what metrics you chose and why.
- **Stamp duty knapsack:** constraint optimization in a real financial workflow.

## Common follow-ups
- "What was the latency profile of the systems you supported?" (know rough numbers: ms-level market making infra vs μs HFT; be honest about which yours was)
- "What broke most often and what did you change to stop it recurring?"
- "How did trading systems at a bank differ from what you'd expect at a prop shop?" (change controls, scale, latency budgets — thoughtful answer wins points)

## Missing knowledge to refresh
- [ ] FIX message anatomy — read a NewOrderSingle and ExecutionReport once
- [ ] ITCH/OUCH one-pager — enough to say what they are
- [ ] Exact meaning of "co-located": exchange datacenter, cross-connects, why it matters
- [ ] Systematic-fund workflow: alpha research → backtest → portfolio construction → execution (Cubist's world; your bank's market-making world differs)
- [ ] Auction mechanics (open/close) — common triage scenario source

## Notes template
```
### System/concept:
What it does:
Latency/consistency requirements:
How it fails:
My related SocGen story:
```
