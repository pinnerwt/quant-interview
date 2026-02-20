# Monte Carlo Option Pricing

**Category:** Simulation / Numerical Methods
**Difficulty:** Medium
**Tags:** Monte Carlo, GBM, variance reduction, option pricing

## Question

Implement a Monte Carlo pricer for:
1. A European call option using geometric Brownian motion (GBM)
2. An Asian call option (payoff depends on average price over the path)

Given: spot S0, strike K, risk-free rate r, volatility sigma, maturity T, N simulations, M time steps.

GBM step: `S(t+dt) = S(t) * exp((r - 0.5*sigma^2)*dt + sigma*sqrt(dt)*Z)` where Z ~ N(0,1).

## Solution Approach

```
For each of N simulations:
    Simulate M steps using GBM
    European: payoff = max(S_T - K, 0)
    Asian: payoff = max(mean(S_path) - K, 0)
price = exp(-r*T) * mean(payoffs)
CI: +/- 1.96 * std(payoffs) / sqrt(N)
```

Variance reduction: antithetic variates (pair Z with -Z), control variates.

- Time: O(N * M)
- Space: O(M) per path if streaming

## Key Edge Cases

- Discretization bias: more steps M reduces it; exact GBM step vs Euler
- Seed control for reproducibility
- Negative prices with Euler scheme on regular (non-log) GBM
- Convergence: standard error ~ 1/sqrt(N)

## Follow-ups

- Barrier options: check path crossing at each step
- Greeks via bump-and-reprice
- Quasi-Monte Carlo (Sobol sequences) for faster convergence
- How to price American options with MC? (Longstaff-Schwartz regression)

## Scoring Guide (out of 10)

- Correct GBM simulation: 3 pts
- Proper discounting: 2 pts
- Confidence interval calculation: 2 pts
- Variance reduction technique: 2 pts
- Handles edge cases (discretization, seed): 1 pt
- Deductions: -2 for wrong discounting; -1 per missed edge case
