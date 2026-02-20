# Birthday Problem and Variants

**Category:** Combinatorics / Probability
**Difficulty:** Medium
**Tags:** birthday paradox, collision probability, pigeonhole principle

## Question

How many people must be in a room before the probability that at least two share a birthday exceeds 50%? Assume 365 days, uniform distribution. How many for 99%?

## Solution

P(no match among n people) = (365/365)(364/365)...(365-n+1)/365

- For 50%: **n = 23**
- For 99%: **n = 57**

Approximation: n ~ sqrt(2 * 365 * ln(1/(1-p)))

Expected number of people until first collision: sqrt(pi * 365 / 2) ~ 23.9

## Follow-ups

- Non-uniform birth distribution actually *increases* collision probability. Why? (Jensen's inequality on the collision probability formula.)
- Expected number of shared birthday *pairs* among n people?
- Birthday problem in hashing / collision resistance in cryptography.
- Generalized birthday problem: k-way collisions.

## Scoring Guide (out of 10)

- Correct formula for P(no match): 3 pts
- Correct answers (23 and 57): 3 pts
- Provides approximation or intuition for why 23 is small: 2 pts
- Discusses non-uniform variant or applications: 2 pts
- Deductions: -1 for incorrect computation; -1 per missed follow-up
