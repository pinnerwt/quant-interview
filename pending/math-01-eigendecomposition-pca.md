# Eigendecomposition and PCA

**Category:** Linear Algebra
**Difficulty:** Medium
**Tags:** eigenvalues, PCA, symmetric matrices, SVD

## Question

Given a symmetric positive semi-definite matrix A, describe its eigendecomposition. Why are eigenvalues guaranteed real and non-negative? How does this relate to PCA? What goes wrong numerically if two eigenvalues are very close?

## Solution

A symmetric matrix A = Q * Lambda * Q^T where Q is orthogonal and Lambda is diagonal.

**Real eigenvalues:** If Av = lambda*v, then lambda * ||v||^2 = v^T A v = (Av)^T v = conj(lambda) * ||v||^2, so lambda is real.

**Non-negative:** v^T A v >= 0 for all v (PSD), so lambda >= 0.

**PCA:** Eigenvectors of the covariance matrix are principal components; eigenvalues = variance explained.

**Near-degenerate eigenvalues:** Eigenvectors in the shared eigenspace are not uniquely determined; any rotation within that subspace is valid. Causes numerical instability and meaningless PC directions.

## Follow-ups

- What if A is not symmetric? (Complex eigenvalues possible; use SVD instead.)
- How does regularization (A + epsilon*I) help?
- Connection between SVD of data matrix X and eigendecomposition of X^T X.
- How to handle missing data before PCA?
- Explained variance ratio and scree plot interpretation.

## Scoring Guide (out of 10)

- States eigendecomposition correctly: 2 pts
- Proves eigenvalues are real: 2 pts
- Proves non-negativity from PSD: 2 pts
- Connects to PCA: 2 pts
- Discusses degenerate case or regularization: 2 pts
- Deductions: -1 per missing proof step; -1 per missed follow-up
