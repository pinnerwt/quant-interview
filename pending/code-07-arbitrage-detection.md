# FX Arbitrage Detection (Negative Cycle)

**Category:** Graph Algorithms / Financial Networks
**Difficulty:** Hard
**Tags:** Bellman-Ford, negative cycles, graph, arbitrage

## Question

Given a table of exchange rates between n currencies, detect if an arbitrage opportunity exists (a sequence of conversions yielding more money than you started with). Find the arbitrage cycle.

Example: USD -> EUR -> GBP -> USD multiplying by > 1.0 means arbitrage.

## Solution Approach

Transform: take -log of each exchange rate. Arbitrage exists iff the graph has a negative-weight cycle.

Use Bellman-Ford:
```
weight[i][j] = -log(rate[i][j])
Run n-1 relaxations from any source
If any edge relaxes on the n-th iteration: negative cycle exists
Trace back predecessor array to recover the cycle
```

- Time: O(V * E) = O(n^3) for dense graph
- Space: O(n^2)

## Key Edge Cases

- Rate of 0: invalid (log undefined); rates must be positive
- Near-zero arbitrage: floating-point precision; add epsilon threshold
- Transaction costs / bid-ask spread: subtract costs before taking log; reduces true arbitrage
- Multiple cycles: find the most profitable one (maximum negative weight)
- Disconnected graph: some currencies not convertible

## Follow-ups

- Real-time streaming rates: incremental Bellman-Ford on changed edges
- Cycle length matters for execution latency; prefer short cycles
- Johnson's algorithm for all-pairs shortest paths in O(V^2 log V + VE)
- How to handle triangular arbitrage specifically (3-cycles only)?

## Scoring Guide (out of 10)

- Log transformation insight: 3 pts
- Correct Bellman-Ford for negative cycle detection: 3 pts
- Cycle recovery from predecessor array: 2 pts
- Handles floating-point and transaction costs: 1 pt
- Discusses real-time or optimization: 1 pt
- Deductions: -3 for missing log transform; -1 per missed edge case
