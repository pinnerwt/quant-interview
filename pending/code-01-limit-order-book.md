# Design a Limit Order Book

**Category:** Data Structures / System Design
**Difficulty:** Hard
**Tags:** order book, sorted containers, hash map, FIFO matching

## Question

Design and implement a limit order book (LOB) that supports:
- `add_order(order_id, side, price, quantity)` -- add a bid or ask
- `cancel_order(order_id)` -- cancel an existing order
- `get_best_bid()` / `get_best_ask()` -- return best price on each side
- `match_orders()` -- match crossing bids/asks and return executed trades

Orders at the same price level follow price-time priority (FIFO).

## Solution Approach

Use two sorted maps (max-heap for bids, min-heap for asks, or `SortedDict` by price). Each price level contains a deque of orders (FIFO). Maintain a hash map `{order_id -> (price, side, pointer)}` for O(1) cancel lookup.

- `add_order`: O(log P) where P = number of price levels
- `cancel_order`: O(1) lookup + O(1) deque removal (with doubly-linked list)
- `get_best_bid/ask`: O(1) with cached top
- `match_orders`: O(k log P) for k fills

## Key Edge Cases

- Partial fills: resting order retains remaining quantity
- Market orders (no price limit): always match at best available
- Self-trade prevention
- Order modification (cancel-and-replace vs. in-place update)
- Thread safety for concurrent submissions (HFT context)
- Empty book edge cases

## Follow-ups

- How would you handle multiple symbols?
- How would you snapshot the book state efficiently?
- How would you optimize for cache locality in an HFT setting?

## Scoring Guide (out of 10)

- Chooses appropriate data structures (sorted + hash): 3 pts
- Handles FIFO correctly at price levels: 2 pts
- Achieves correct time complexities: 2 pts
- Handles partial fills and edge cases: 2 pts
- Discusses concurrency or optimization: 1 pt
- Deductions: -2 for O(n) cancel; -1 per missed edge case
