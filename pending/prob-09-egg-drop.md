# Egg Drop Problem

**Category:** Brainteaser / Dynamic Programming
**Difficulty:** Hard
**Tags:** minimax, dynamic programming, optimization

## Question

You have 2 eggs and a 100-floor building. An egg breaks if dropped from floor F or above, and survives below F. Find F using the minimum worst-case number of drops. What is your strategy?

## Solution

With a budget of k drops, using a decreasing-interval strategy: drop egg 1 at floors k, k+(k-1), k+(k-1)+(k-2), ..., covering at most k(k+1)/2 floors.

For 100: solve k(k+1)/2 >= 100 => k = 14 (since 14*15/2 = 105 >= 100).

**Strategy:** Drop egg 1 at floor 14, then 27, then 39, 50, 60, 69, 77, 84, 90, 95, 99, 100. If it breaks, use egg 2 to linearly scan the interval below.

**Answer: 14 drops worst-case.**

## Follow-ups

- What with 3 eggs? (O(N^{1/3}) drops.)
- Infinite eggs? (Binary search: ceil(log2(100)) = 7 drops.)
- General formula for E eggs and N floors?
- What if you want to minimize *expected* drops instead of worst-case?
- What if breaking probability is stochastic (not deterministic threshold)?

## Scoring Guide (out of 10)

- Identifies the worst-case optimization framing: 2 pts
- Derives the k(k+1)/2 formula or equivalent reasoning: 3 pts
- Gets 14 as the answer: 2 pts
- Describes the decreasing-interval strategy: 2 pts
- Generalizes to E eggs: 1 pt
- Deductions: -2 for no formal reasoning; -1 per missed generalization
