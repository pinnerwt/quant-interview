# Implied Volatility via Root Finding

**Category:** Numerical Methods
**Difficulty:** Medium
**Tags:** Newton-Raphson, bisection, Black-Scholes, root finding

## Question

Given an observed market price C_market for a European call and all other parameters (S, K, r, T), compute implied volatility by numerically inverting the Black-Scholes formula. Implement:
1. Bisection method
2. Newton-Raphson using vega as the derivative

BS call: `C(sigma) = S*N(d1) - K*exp(-rT)*N(d2)` where
`d1 = (ln(S/K) + (r + 0.5*sigma^2)*T) / (sigma*sqrt(T))`, `d2 = d1 - sigma*sqrt(T)`.

## Solution Approach

**Bisection:** Bracket [sigma_low=1e-6, sigma_high=5.0].
```
while sigma_high - sigma_low > tol:
    mid = (sigma_high + sigma_low) / 2
    if BS(mid) > C_market: sigma_high = mid
    else: sigma_low = mid
```

**Newton-Raphson:** `sigma_new = sigma - (BS(sigma) - C_market) / vega(sigma)`
where `vega = S * sqrt(T) * phi(d1)` (phi = standard normal PDF).
Converges in ~5 iterations from a good starting point.

## Key Edge Cases

- Deep ITM/OTM: vega ~ 0, Newton diverges; fall back to bisection
- C_market < intrinsic value: no valid IV exists (arbitrage)
- Very short expiry (T -> 0): numerical instability in d1, d2
- Negative implied vol: error in input
- Put-call parity to convert put price to call

## Follow-ups

- Brent's method as a hybrid (bisection reliability + secant speed)
- How to handle IV surface calibration across strikes and maturities?
- Jaeckel's method for machine-precision IV in 2 iterations

## Scoring Guide (out of 10)

- Correct BS formula implementation: 2 pts
- Working bisection: 2 pts
- Working Newton-Raphson with vega: 3 pts
- Handles edge cases (deep ITM/OTM, near-expiry): 2 pts
- Discusses convergence properties: 1 pt
- Deductions: -2 for wrong vega; -1 per missed edge case
