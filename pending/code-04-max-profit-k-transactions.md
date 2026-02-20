# Maximum Profit with K Transactions

**Category:** Dynamic Programming
**Difficulty:** Medium-Hard
**Tags:** DP, stock trading, optimization

## Question

Given a time series of daily stock prices and an integer k, find the maximum profit achievable using at most k buy-sell transactions. You must sell before buying again. Extend: add a transaction cost c per trade.

## Solution Approach

DP: `dp[i][j]` = max profit using at most i transactions through day j.

```
dp[i][j] = max(dp[i][j-1],                           // don't trade on day j
               max over m<j: prices[j] - prices[m] + dp[i-1][m])  // sell on day j
```

Optimize inner max with running variable: `best = max(dp[i-1][m] - prices[m])` for m <= j.

With cost c: subtract c from each sell: `prices[j] - prices[m] - c + dp[i-1][m]`.

- Time: O(n*k)
- Space: O(n) with rolling arrays

**Optimization:** If k >= n/2, unlimited transactions (greedy: sum all positive diffs).

## Key Edge Cases

- k = 0 or n = 0: return 0
- k >= n/2: reduce to unlimited case
- Strictly decreasing prices: answer is 0
- Single price: answer is 0
- Cooldown period after sell
- Short selling allowed: different DP states (long, short, flat)

## Follow-ups

- What if you can hold at most 1 share at a time but have no limit on transactions?
- What if there is a 1-day cooldown after selling?
- What about continuous vs discrete returns?

## Scoring Guide (out of 10)

- Correct DP formulation: 3 pts
- Optimizes to O(nk) with running max: 3 pts
- Handles k >= n/2 optimization: 2 pts
- Edge cases (empty, decreasing): 1 pt
- Extension with costs or cooldown: 1 pt
- Deductions: -2 for O(n^2*k); -1 per missed edge case
