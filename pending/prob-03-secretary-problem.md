# The Secretary Problem (Optimal Stopping)

**Category:** Optimal Stopping / Game Theory
**Difficulty:** Hard
**Tags:** optimal stopping, 1/e law, sequential decision making

## Question

You interview N candidates one by one in random order. After each interview you must immediately decide to hire or reject (no callbacks). What strategy maximizes the probability of hiring the best candidate, and what is that probability for large N?

## Solution

The optimal strategy: reject the first k-1 candidates (observation phase), then hire the first candidate better than all previously seen.

Optimal k ~ N/e. The probability of success ~ **1/e ~ 36.8%** for large N.

Proof sketch: P(win | threshold k) = sum_{i=k}^{N} P(best is at position i) * P(best of first i-1 is in first k-1) = sum (1/N) * (k-1)/(i-1). For large N, this approximates (k/N) * ln(N/k), maximized when k/N = 1/e.

## Follow-ups

- How does the answer change for small N (e.g., N=3)? Work out exactly.
- What if you want to maximize expected rank instead of P(best)?
- What if you can recall the last rejected candidate with probability p?
- Connection to American option pricing (optimal exercise).

## Scoring Guide (out of 10)

- Identifies the "observe then pick" structure: 2 pts
- Derives or states the 1/e threshold: 3 pts
- Computes or approximates the success probability: 3 pts
- Explores edge cases or connections: 2 pts
- Deductions: -2 if no formal derivation attempted; -1 per missed follow-up
