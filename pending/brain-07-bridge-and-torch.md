# Bridge and Torch Problem

**Category:** Brain Teaser / Optimization
**Difficulty:** Medium
**Tags:** optimization, backward reasoning, counterintuitive pairing

## Question

Four people cross a bridge at night with one torch. Bridge holds max 2 people; they walk at the slower person's speed. Crossing times: Alice=1, Bob=2, Charlie=5, Dave=10 minutes. Torch must be carried on every crossing. What is the minimum total time?

## Solution

**Naive (fastest escort):** Alice shuttles everyone: (1+10) + 1 + (1+5) + 1 + (1+2) = 22 min. Too slow.

**Optimal: 17 minutes.**

1. Alice + Bob cross: **2 min** (total: 2)
2. Alice returns: **1 min** (total: 3)
3. Charlie + Dave cross: **10 min** (total: 13)
4. Bob returns: **2 min** (total: 15)
5. Alice + Bob cross: **2 min** (total: 17)

**Key insight:** Pair the two slowest together (cost = 10 instead of 10+5=15 separately). The "wasted" Bob return trip (2 min) is cheaper than the savings (5 min).

## Follow-ups

- 5 people: times 1, 2, 5, 8, 12? (Compare: 2*fast + slow1 + slow2 vs fast + 2*second_fast + slow for each pair of slowest.)
- Two torches available?
- Prove 17 is optimal. (At least 2 return trips needed; min return cost = 1+2=3; forward crossing of C+D together = 10; A+B twice = 4; total = 3+10+4=17.)

## Scoring Guide (out of 10)

- Considers naive approach and finds it suboptimal: 2 pts
- Pairs the two slowest together: 3 pts
- Gets 17 minutes: 3 pts
- Explains why this is optimal: 1 pt
- Generalizes the strategy: 1 pt
- Deductions: -3 for only finding 19 or 22; -1 per logical error
