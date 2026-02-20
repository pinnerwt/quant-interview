# Clock Hands Angle

**Category:** Mental Math / Geometric
**Difficulty:** Easy-Medium
**Tags:** angular arithmetic, trap question, precision

## Question

What is the angle between the hour and minute hands at 3:15?

## Solution

**Minute hand:** 15 min * 6 deg/min = 90 degrees (points at 3).

**Hour hand:** At 3:00 it's at 90 degrees. By 3:15 it has moved: 15 min * 0.5 deg/min = 7.5 degrees past the 3.

Hour hand at 97.5 degrees, minute hand at 90 degrees.

**Angle = 7.5 degrees**

The classic trap: candidates say 0 degrees ("both at 3") or 90 degrees. The hour hand is NOT stationary between hours.

## Key Formulas

- Minute hand: 6 degrees/minute
- Hour hand: 0.5 degrees/minute
- General formula: |30H - 5.5M| degrees (where H=hour, M=minutes)
- At 3:15: |30*3 - 5.5*15| = |90 - 82.5| = 7.5

## Follow-ups

- At what time between 3 and 4 do the hands overlap? (3:16:21.8, or 180/11 min past 3.)
- How many times a day do they overlap? (22 times.)
- Angle at 6:22? (|180 - 121| = 59 degrees... but check: 30*6 - 5.5*22 = 180 - 121 = 59.)

## Scoring Guide (out of 10)

- Avoids the 0-degree trap: 3 pts
- Computes hour hand movement (0.5 deg/min): 3 pts
- Gets 7.5 degrees: 3 pts
- Discusses overlap time or generalizes: 1 pt
- Deductions: -5 for saying 0; -3 for saying 90
