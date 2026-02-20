# Optimal Stopping Simulation (Secretary Problem)

**Category:** Simulation / Dynamic Programming
**Difficulty:** Medium
**Tags:** optimal stopping, 1/e rule, simulation, coding

## Question

You observe n numbers drawn sequentially from U(0,1). After seeing each, you must accept or pass (no going back). Implement:

1. The optimal stopping strategy (observe first n/e, then accept next number beating all seen)
2. Empirical win probability over many trials
3. Extension: what if you get k chances to accept (not just 1)?

## Solution

```python
import math, random

def secretary(n, trials=100_000):
    wins = 0
    skip = int(n / math.e)
    for _ in range(trials):
        vals = [random.random() for _ in range(n)]
        if skip == 0:
            best_in_skip = -1
        else:
            best_in_skip = max(vals[:skip])
        chosen = None
        for v in vals[skip:]:
            if v > best_in_skip:
                chosen = v
                break
        if chosen is not None and chosen == max(vals):
            wins += 1
    return wins / trials  # converges to ~1/e ~ 0.368
```

For k chances: DP with state `(position, chances_left, running_max)`.

## Key Edge Cases

- n = 1: must accept (win probability = 1)
- skip = 0: accept the first element
- Ties / duplicates: strict inequality may never trigger
- Unknown n: use time-based threshold
- Connection to American option exercise

## Follow-ups

- Minimize expected rank instead of maximizing P(best)?
- What is the optimal threshold for n=3 exactly? (skip 1, accept next > first)
- Multiple secretaries (k > 1 positions to fill)?

## Scoring Guide (out of 10)

- Correct implementation of 1/e strategy: 3 pts
- Proper empirical estimation with enough trials: 2 pts
- Result converges near 0.368: 2 pts
- Handles edge cases (n=1, ties): 2 pts
- Extends to k chances: 1 pt
- Deductions: -2 for off-by-one in skip; -1 per missed edge case
