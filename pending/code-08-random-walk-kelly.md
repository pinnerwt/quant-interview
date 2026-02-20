# Gambler's Ruin Simulation and Kelly Criterion

**Category:** Simulation / Probability / Dynamic Programming
**Difficulty:** Medium
**Tags:** random walk, Kelly criterion, simulation, optimal bet sizing

## Question

A trader starts with $N and bets $1 each round. Win $1 with probability p, lose $1 with probability (1-p). Game ends at $0 (ruin) or $M (target).

1. Simulate and estimate ruin probability and expected duration
2. Derive exact ruin probability analytically
3. Implement DP for expected time to absorption
4. Extend: Kelly criterion for optimal bet sizing

## Solution

**Analytical ruin probability** (p != 0.5):
P(ruin | start=N) = ((q/p)^N - (q/p)^M) / (1 - (q/p)^M)

**Kelly fraction** for even-money bets: f* = 2p - 1 (bet this fraction of bankroll to maximize long-run log-wealth growth).

**DP for expected duration:**
E[T | i] = 1 + p*E[T | i+1] + q*E[T | i-1], boundary E[T|0] = E[T|M] = 0.
Tridiagonal linear system.

**Fair game (p=0.5):** P(ruin) = 1 - N/M; E[T] = N*(M-N).

## Key Edge Cases

- p = 0.5: different formulas (linear, not exponential)
- p > 0.5 but M very large: ruin still possible
- Fractional Kelly (quarter-Kelly): reduces variance at cost of growth
- Multi-asset Kelly: quadratic optimization
- Continuous approximation vs discrete walk

## Follow-ups

- How does this connect to portfolio risk management?
- What is the distribution of ruin time, not just the expectation?
- How to simulate efficiently for very large M?

## Scoring Guide (out of 10)

- Correct simulation implementation: 2 pts
- Analytical ruin formula: 3 pts
- DP setup for expected duration: 2 pts
- Kelly criterion derivation: 2 pts
- Edge cases (p=0.5, limits): 1 pt
- Deductions: -2 for wrong formula; -1 per missed edge case
