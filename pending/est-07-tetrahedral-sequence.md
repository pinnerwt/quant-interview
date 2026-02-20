# Tetrahedral Number Sequence

**Category:** Number Sense / Pattern Recognition
**Difficulty:** Medium
**Tags:** sequences, finite differences, tetrahedral numbers

## Question

What is the next term: 1, 4, 10, 20, 35, 56, 84, ?

## Solution

**First differences:** 3, 6, 10, 15, 21, 28
**Second differences:** 3, 4, 5, 6, 7

Second differences increase by 1. Next second difference: **8**.
Next first difference: 28 + 8 = **36**.
Next term: 84 + 36 = **120**.

**Verification:** These are tetrahedral numbers: T(n) = n(n+1)(n+2)/6.
T(8) = 8*9*10/6 = 720/6 = **120**.

## Key Technique

When first differences don't show a pattern, take second differences. If those are arithmetic (constant increment), the sequence is a cubic polynomial (degree 3). Tetrahedral numbers are C(n+2, 3).

## Follow-ups

- What is the closed form? (n(n+1)(n+2)/6 = C(n+2,3))
- What are the first differences? (Triangular numbers: n(n+1)/2)
- If second differences were constant, what would the sequence be? (Quadratic polynomial.)
- General: k-th level of differences constant => polynomial of degree k.

## Scoring Guide (out of 10)

- Takes first differences: 2 pts
- Takes second differences and finds +1 pattern: 3 pts
- Computes next term = 120: 3 pts
- Identifies as tetrahedral numbers: 1 pt
- States closed form: 1 pt
- Deductions: -2 for guessing without method; -1 for arithmetic error
