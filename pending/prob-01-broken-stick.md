# The Broken Stick Problem

**Category:** Probability / Geometric Probability
**Difficulty:** Medium
**Tags:** uniform distribution, triangle inequality, geometric probability

## Question

A stick is broken at two uniformly random points. What is the probability that the three resulting pieces can form a triangle?

## Solution

Let the two break points be X and Y, both uniform on [0,1]. The three pieces have lengths min(X,Y), |X-Y|, and 1-max(X,Y). For a triangle, each piece must be less than 1/2 (triangle inequality: each side < sum of other two, and total length = 1). The favorable region in the unit square has area 1/4.

**Probability = 1/4**

## Follow-ups

- What if the stick is broken at ONE random point and then one of the two pieces is chosen at random to be broken again? (Answer still 1/4 but derivation differs.)
- What is the expected length of the longest piece?
- Generalization: n breaks producing n+1 pieces -- probability they form an (n+1)-gon?

## Scoring Guide (out of 10)

- Correctly sets up uniform random variables: 2 pts
- Identifies the triangle inequality condition (each piece < 1/2): 3 pts
- Computes the geometric probability correctly: 3 pts
- Discusses at least one follow-up or edge case: 2 pts
- Deductions: -1 for each unconsidered edge case when prompted
