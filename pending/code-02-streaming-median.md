# Streaming Median / Running Percentile

**Category:** Data Structures / Streaming Statistics
**Difficulty:** Medium
**Tags:** two heaps, sliding window, online algorithm

## Question

Design a data structure that processes a stream of integers and supports:
- `add(x)` -- insert a number
- `get_median()` -- return the current median in O(1)

Follow-up: generalize to arbitrary percentiles and support a sliding window of the last k elements.

## Solution Approach

Use two heaps: max-heap for the lower half, min-heap for the upper half. On each `add`, insert and rebalance so sizes differ by at most 1. Median is the top of the larger heap (or average of both tops).

- `add`: O(log n)
- `get_median`: O(1)

For sliding window: use a sorted container or augmented BST with O(log k) delete. Alternatively, lazy deletion with a "graveyard" set.

## Key Edge Cases

- Even vs. odd count (average of two middle elements)
- Duplicate values
- Integer overflow when averaging two large values
- Empty stream
- For sliding window: efficient eviction of expired elements

## Follow-ups

- Arbitrary quantile (e.g., 95th percentile): split heaps with ratio phi vs (1-phi)
- Approximate median in O(1) space: reservoir sampling or count-min sketch
- Distributed streaming median across multiple machines

## Scoring Guide (out of 10)

- Two-heap approach: 3 pts
- Correct rebalancing logic: 2 pts
- O(log n) add, O(1) median: 2 pts
- Handles even/odd and edge cases: 2 pts
- Extends to sliding window or quantiles: 1 pt
- Deductions: -2 for O(n) median; -1 per missed edge case
