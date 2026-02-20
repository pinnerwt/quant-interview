# Dice Rolling Game with Optimal Strategy

**Category:** Expected Value / Dynamic Programming
**Difficulty:** Medium
**Tags:** backward induction, optimal stopping, expected value

## Question

You roll a fair six-sided die. You may stop and collect the face value in dollars, or roll again (up to 3 total rolls). You always collect the value of your last roll. What is your optimal strategy and expected payout?

## Solution

Work backwards:

- **Roll 3 (last):** Must take it. E = 3.5
- **Roll 2:** Roll again only if current value < 3.5 (i.e., <= 3). E = P(keep) * E[keep] + P(roll) * E[roll3] = (3/6)(5) + (3/6)(3.5) = (15 + 10.5)/6 = **4.25**
  - E[keep | keep] = (4+5+6)/3 = 5
- **Roll 1:** Roll again only if current value < 4.25 (i.e., <= 4). E = (4/6)(4.25) + (1/6)(5) + (1/6)(6) = (17 + 5 + 6)/6 = **14/3 ~ 4.67**

## Follow-ups

- What if you can roll infinitely many times? (E -> 6 trivially.)
- What if each re-roll costs $c? How does optimal threshold change?
- What if the die is biased?
- What if you want to maximize P(getting >= 5) instead of expected value?
- What if you can roll at most N times? General formula?

## Scoring Guide (out of 10)

- Uses backward induction correctly: 3 pts
- Computes each stage correctly: 3 pts
- States the optimal strategy (thresholds): 2 pts
- Considers at least one extension: 2 pts
- Deductions: -2 for not using backward induction; -1 per computational error
