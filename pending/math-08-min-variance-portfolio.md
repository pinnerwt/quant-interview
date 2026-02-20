# Minimum Variance Portfolio and Covariance Estimation

**Category:** Linear Algebra / Mathematical Finance
**Difficulty:** Hard
**Tags:** portfolio optimization, covariance matrix, eigenvalues, shrinkage

## Question

Given a covariance matrix Sigma of n asset returns, find the minimum variance portfolio. What does the smallest eigenvalue tell you? What if Sigma is estimated from a small sample (T < n)?

## Solution

**Minimum variance portfolio:** Minimize w^T Sigma w subject to w^T 1 = 1.

Lagrangian: w* = Sigma^{-1} 1 / (1^T Sigma^{-1} 1)

**Smallest eigenvalue:** lambda_min corresponds to the direction of minimum variance. If very small, there exists a near-zero-variance portfolio (near-arbitrage or ill-conditioning).

**Small sample (T < n):** Sample covariance has rank <= T < n, so it's singular. Many eigenvalues are exactly zero. Sigma^{-1} doesn't exist.

**Remedies:**
- Factor models (reduce dimensionality)
- Shrinkage estimators (Ledoit-Wolf): Sigma_shrunk = alpha * Sigma_sample + (1-alpha) * F
- Regularization (Sigma + lambda * I)
- Use pseudoinverse on factor structure

## Follow-ups

- Marchenko-Pastur distribution: how do spurious eigenvalues behave in random matrix theory?
- Short-sale constraints change the optimization (inequality constrained QP).
- Is min-variance the same as max-Sharpe portfolio? (No, unless expected returns are equal.)
- How does estimation error in Sigma propagate to portfolio weights?

## Scoring Guide (out of 10)

- Derives the min-variance portfolio: 3 pts
- Interprets smallest eigenvalue: 2 pts
- Identifies the T < n problem: 2 pts
- Discusses remedies (shrinkage, factor models): 2 pts
- Mentions random matrix theory or advanced topics: 1 pt
- Deductions: -2 for wrong optimization; -1 per missed issue
