# Least Squares and the Pseudoinverse

**Category:** Linear Algebra
**Difficulty:** Medium
**Tags:** normal equations, pseudoinverse, SVD, regression

## Question

You have an overdetermined system Ax = b (m > n). Derive the normal equations for the least squares solution. When is the solution unique? What is the pseudoinverse?

## Solution

Minimize ||Ax - b||^2. Taking gradient, setting to zero:
2 A^T (Ax - b) = 0 => **A^T A x = A^T b** (Normal Equations)

**Unique** iff A^T A is invertible iff A has full column rank (rank = n).
Solution: **x = (A^T A)^{-1} A^T b**

**Pseudoinverse:** When A has full column rank: A^+ = (A^T A)^{-1} A^T.
In general (via SVD: A = U Sigma V^T): A^+ = V Sigma^+ U^T where Sigma^+ inverts nonzero singular values. Gives minimum-norm least squares solution in all cases.

**Geometric interpretation:** x_hat projects b onto column space of A.

## Follow-ups

- Rank-deficient A: infinitely many LS solutions; pseudoinverse gives minimum norm.
- Numerical instability when A^T A ~ singular: use ridge regression (A^T A + lambda I).
- QR decomposition as numerically stable alternative to normal equations.
- Connection to linear regression: OLS estimator is exactly this.

## Scoring Guide (out of 10)

- Derives normal equations from minimization: 3 pts
- Conditions for uniqueness (full column rank): 2 pts
- Defines pseudoinverse correctly: 2 pts
- Geometric interpretation: 1 pt
- Discusses numerical stability / regularization: 2 pts
- Deductions: -2 for incorrect derivation; -1 per missed concept
