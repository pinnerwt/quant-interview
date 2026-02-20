# Poisson Processes and Jump-Diffusion

**Category:** Stochastic Processes
**Difficulty:** Hard
**Tags:** Poisson process, Merton model, jump-diffusion, incomplete markets

## Question

Define a Poisson process N_t with rate lambda. Compute E[N_t] and Var(N_t). Consider the jump-diffusion: dS_t = mu*S_t dt + sigma*S_t dW_t + S_{t-}(e^J - 1) dN_t where J ~ N(mu_J, sigma_J^2). What is E[S_T]? Why does Black-Scholes fail here?

## Solution

**Poisson process:** E[N_t] = lambda*t, Var(N_t) = lambda*t.

**Jump-diffusion expectation:**
dE[S_t]/dt = [mu + lambda*(E[e^J] - 1)] * E[S_t]
= [mu + lambda*(exp(mu_J + sigma_J^2/2) - 1)] * E[S_t]

**E[S_T] = S_0 * exp([mu + lambda*(exp(mu_J + sigma_J^2/2) - 1)] * T)**

**Why BS fails:**
1. Jumps create discontinuous paths -- can't hedge continuously
2. Market is incomplete: jump risk not spanned by stock + bond
3. Log returns have fat tails and skewness (not lognormal)

## Follow-ups

- Merton (1976) call pricing: series of weighted BS prices conditioned on jump count.
- How to calibrate lambda and jump parameters from market data?
- Diffusion risk (hedgeable) vs jump risk (not hedgeable).
- What is the variance of S_T in this model?
- How does this relate to the volatility smile?

## Scoring Guide (out of 10)

- Poisson process moments: 2 pts
- Derives E[S_T] correctly: 3 pts
- Explains why BS fails (at least 2 reasons): 3 pts
- Discusses Merton's solution approach: 1 pt
- Market incompleteness understanding: 1 pt
- Deductions: -2 for wrong E[S_T]; -1 per missed failure reason
