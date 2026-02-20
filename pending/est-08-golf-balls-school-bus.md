# Golf Balls in a School Bus

**Category:** Fermi Estimation / Spatial
**Difficulty:** Easy-Medium
**Tags:** volume estimation, packing, 3D reasoning

## Question

How many golf balls fit in a standard school bus?

## Solution Approach

**Bus interior volume:**
- Length ~6m, width ~2m, height ~1.5m = ~18 m^3
- Seats and structure take ~30%: usable ~12 m^3

**Golf ball volume:**
- Diameter ~4.3 cm, radius ~2.15 cm
- V = (4/3)*pi*r^3 ~ 42 cm^3 ~ 40 cm^3

**Packing efficiency:**
- Random sphere packing ~ 64%
- Effective volume per ball: 40/0.64 ~ 63 cm^3

**Count:**
- 12 m^3 = 12,000,000 cm^3
- 12,000,000 / 63 ~ **190,000 golf balls**

Reasonable range: **150,000-300,000** depending on assumptions about interior space.

## What Interviewers Test

- Volume decomposition (3D geometric reasoning)
- Packing factor awareness (not treating balls as cubes)
- Clear assumptions stated
- Order of magnitude, not false precision

## Common Mistakes

- Using exterior dimensions instead of interior
- Ignoring packing efficiency (40% overcount)
- cm^3 vs m^3 conversion errors (off by 10^6)
- Spending too long on precision vs getting to a defensible range

## Scoring Guide (out of 10)

- Reasonable bus volume estimate: 3 pts
- Correct golf ball volume: 2 pts
- Accounts for packing efficiency: 2 pts
- Final answer within 3x of ~200k: 2 pts
- States assumptions clearly: 1 pt
- Deductions: -2 for no packing factor; -2 for unit errors
