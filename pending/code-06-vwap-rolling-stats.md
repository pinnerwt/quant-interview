# VWAP and Rolling Statistics Engine

**Category:** Data Structures / Streaming / Financial Engineering
**Difficulty:** Hard
**Tags:** streaming, VWAP, TWAP, online variance, Welford's algorithm

## Question

Design a system that consumes trade events `(timestamp, price, volume)` and supports:
- `vwap(t1, t2)`: volume-weighted average price over a time window
- `twap(t1, t2)`: time-weighted average price
- `rolling_std(window_seconds)`: rolling standard deviation of prices
- `add_trade(timestamp, price, volume)`: insert new trade

Timestamps arrive mostly in order, with occasional late events up to 1 second.

## Solution Approach

Maintain a deque sorted by timestamp. For VWAP: binary search for [t1,t2], compute sum(price*volume)/sum(volume). Use prefix sums for O(1) range queries after O(log n) index lookup.

For rolling std: use Welford's online algorithm (avoids catastrophic cancellation). Maintain running mean and M2 values; evict expired elements from deque.

For late arrivals: insert into correct position (sorted), update affected prefix sums.

- `add_trade`: O(log n) amortized
- `vwap/twap`: O(log n) with prefix sums

## Key Edge Cases

- Zero volume in window: return None/NaN, not divide-by-zero
- Numerical precision: use Welford's, not naive sum_x2/n - (sum_x/n)^2
- Out-of-order events: invalidate and recompute partial prefix sums
- Time gaps (no trades for minutes): TWAP must account for elapsed time
- Multiple symbols: partition by symbol

## Follow-ups

- How to distribute across multiple machines?
- How to handle corrections/cancellations of past trades?
- Segment tree approach for arbitrary range queries with updates?

## Scoring Guide (out of 10)

- Correct VWAP/TWAP computation: 3 pts
- Efficient data structure choices: 2 pts
- Welford's for numerical stability: 2 pts
- Handles late arrivals and edge cases: 2 pts
- Discusses scalability: 1 pt
- Deductions: -2 for naive variance; -1 per missed edge case
