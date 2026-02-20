# Burning Ropes -- Measure 45 Minutes

**Category:** Brain Teaser / Resource Puzzle
**Difficulty:** Easy-Medium
**Tags:** lateral thinking, non-uniform rate, dual ignition

## Question

You have two ropes and a lighter. Each rope burns in exactly 60 minutes, but they are non-uniform (different sections burn at different rates). You cannot cut or measure the ropes. How do you measure exactly 45 minutes?

## Solution

Key insight: lighting a rope from both ends makes it burn in exactly 30 minutes (regardless of non-uniformity).

1. **t=0:** Light Rope A from both ends, Rope B from one end.
2. **t=30:** Rope A burns out. Immediately light the other end of Rope B.
3. **t=45:** Rope B burns out (it had 30 min remaining, halved to 15 by dual ignition).

**Total: 45 minutes.**

## Follow-ups

- Can you measure 15 minutes with two ropes? (Yes: use the technique to get the 15-minute segment.)
- Can you measure 22.5 minutes? (Yes: with 3 ropes, nest the technique.)
- What times are achievable with n ropes? (Multiples of 60/2^k for various k, combined.)

## Scoring Guide (out of 10)

- Identifies dual-ignition = half burn time: 4 pts
- Correct sequence (A both ends, B one end, then light B's other end at 30): 4 pts
- Verifies the timing (30 + 15 = 45): 1 pt
- Discusses generalizations: 1 pt
- Deductions: -4 for missing the dual-ignition insight; -2 for wrong sequence
