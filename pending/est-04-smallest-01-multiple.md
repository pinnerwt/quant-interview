# Smallest Multiple of 15 Using Only Digits 0 and 1

**Category:** Number Sense / Divisibility
**Difficulty:** Medium
**Tags:** divisibility rules, digit constraints, number theory

## Question

What is the smallest positive integer that is a multiple of 15 and contains only the digits 0 and 1?

## Solution

15 = 3 x 5.

**Divisible by 5:** Must end in 0 (since only 0 and 1 available, can't end in 5).

**Divisible by 3:** Digit sum must be divisible by 3. Only 1s contribute, so need exactly 3 (or 6, 9, ...) ones.

**Minimize digits:** Use exactly three 1s, ending in 0. Smallest: place 1s as far left as possible.

- 3-digit numbers ending in 0: 100 (sum=1), 110 (sum=2). Neither divisible by 3.
- 4-digit: **1110** (sum=3, ends in 0). Check: 1110/15 = 74. Yes!

**Answer: 1,110**

## Follow-ups

- Smallest multiple of 7 using only 1s? (111111 -- 6 ones. 111111/7 = 15873.)
- Smallest multiple of 12 using only 0s and 1s? (12 = 4*3. Div by 4: last two digits form multiple of 4, so must end in 00. Div by 3: need 3 ones. Answer: 11100.)
- Can you always find such a number for any n? (Yes, by pigeonhole principle on remainders of 1, 11, 111, ...)

## Scoring Guide (out of 10)

- Decomposes 15 = 3 x 5: 2 pts
- Identifies "ends in 0" from divisibility by 5: 2 pts
- Identifies digit sum divisible by 3: 2 pts
- Minimizes to 1110: 3 pts
- Generalizes or proves existence: 1 pt
- Deductions: -2 for brute-force enumeration; -1 per missed rule
