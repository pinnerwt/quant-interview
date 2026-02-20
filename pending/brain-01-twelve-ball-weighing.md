# The 12-Ball Weighing Problem

**Category:** Brain Teaser / Logic
**Difficulty:** Hard
**Tags:** weighing, information theory, ternary search

## Question

You have 12 identical-looking balls. One is either heavier or lighter than the rest -- you don't know which. Using a balance scale exactly 3 times, identify the odd ball AND determine whether it is heavier or lighter.

## Solution

Each weighing has 3 outcomes (left heavy, right heavy, balanced), so 3 weighings give 3^3 = 27 outcomes -- enough for 24 possibilities (12 balls x 2 states).

**Weighing 1:** {1,2,3,4} vs {5,6,7,8}. Balls {9,10,11,12} sit out.

**Case A (balanced):** Odd ball is in {9,10,11,12}.
- W2: {9,10,11} vs {1,2,3} (known normals). If balanced: ball 12 is odd, W3 determines heavy/light. If unbalanced: narrow to 3 balls with known direction, W3 resolves.

**Case B ({1,2,3,4} heavy):** Odd ball is heavy in {1,2,3,4} or light in {5,6,7,8}.
- W2: {1,2,5} vs {3,6,N} (N=known normal). Each outcome narrows to 2-3 candidates, resolved by W3.

Case C is symmetric to B.

## Follow-ups

- What if you only need to identify the ball (not heavy/light)? (Can handle up to 3^n balls in n weighings.)
- What about 13 balls if you know the odd one is heavier? (Yes, 13 possibilities < 27.)
- Information-theoretic lower bound: why 3 weighings can't handle 14 balls with unknown direction?

## Scoring Guide (out of 10)

- Information-theoretic framing (27 outcomes vs 24 possibilities): 2 pts
- Correct first weighing (4 vs 4): 2 pts
- Handles balanced case correctly: 2 pts
- Handles unbalanced case with swapping strategy: 3 pts
- Generalizes or discusses bounds: 1 pt
- Deductions: -2 for incorrect case analysis; -1 per logical gap
