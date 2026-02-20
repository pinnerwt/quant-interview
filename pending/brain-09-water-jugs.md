# Water Jugs -- Measure 4 Gallons

**Category:** Brain Teaser / State Space
**Difficulty:** Easy-Medium
**Tags:** BFS, GCD, state space, Bezout's identity

## Question

You have a 5-gallon jug, a 3-gallon jug, and unlimited water. Neither has markings. How do you measure exactly 4 gallons?

## Solution

**Steps:** (5-jug, 3-jug)
1. Fill the 5-gallon: **(5, 0)**
2. Pour into 3 until full: **(2, 3)**
3. Empty the 3: **(2, 0)**
4. Pour 2 into 3: **(0, 2)**
5. Fill the 5: **(5, 2)**
6. Pour from 5 into 3 (3 needs 1 more): **(4, 3)**

The 5-gallon jug now holds exactly **4 gallons**.

**Mathematical guarantee:** GCD(5,3) = 1, so any integer from 0 to 5 is achievable (Bezout's identity: 5*2 - 3*2 = 4).

## Follow-ups

- 6-gallon and 4-gallon jugs, want 3 gallons? (GCD(6,4) = 2, which doesn't divide 3 -- impossible.)
- General: when can you measure k with jugs a,b? (Iff k is a multiple of GCD(a,b) and k <= max(a,b).)
- Minimum number of pours for this problem? (6 steps, verifiable by BFS on the state space.)
- How would you code this as a graph search?

## Scoring Guide (out of 10)

- Correct procedure to reach 4 gallons: 5 pts
- States each intermediate state clearly: 2 pts
- Mentions GCD condition: 2 pts
- Discusses impossibility cases or minimum steps: 1 pt
- Deductions: -2 per incorrect pour; -1 for no state tracking
