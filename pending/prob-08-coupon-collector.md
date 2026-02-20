# Coupon Collector Problem

**Category:** Expected Value / Combinatorics
**Difficulty:** Medium-Hard
**Tags:** harmonic numbers, geometric distribution, coupon collector

## Question

There are N distinct coupons. Each box of cereal contains one coupon drawn uniformly at random. How many boxes do you expect to buy to collect all N coupons?

## Solution

When you have k coupons, P(new coupon) = (N-k)/N. Expected boxes for the next new coupon = N/(N-k) (geometric distribution).

Total: E = N * (1/N + 1/(N-1) + ... + 1) = **N * H_N** where H_N is the N-th harmonic number.

For large N: E ~ N * ln(N) + gamma * N + 1/2, where gamma ~ 0.5772 (Euler-Mascheroni).

Example: N = 6 (dice faces): E = 6 * (1 + 1/2 + 1/3 + 1/4 + 1/5 + 1/6) = **14.7**

## Follow-ups

- What is the variance? Var ~ N^2 * pi^2/6 for large N.
- What if coupons are not equally likely? (No closed form in general; problem becomes harder.)
- Double dixie cup: how many boxes to collect at least 2 of each?
- What if you stop after M boxes -- distribution of distinct coupons collected?
- Connection to species sampling and biodiversity estimation.

## Scoring Guide (out of 10)

- Identifies the geometric waiting time structure: 3 pts
- Derives E = N * H_N: 3 pts
- Computes a concrete example: 2 pts
- Discusses variance or non-uniform variant: 2 pts
- Deductions: -2 for no derivation; -1 per missed edge case
