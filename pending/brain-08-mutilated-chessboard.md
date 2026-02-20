# The Mutilated Chessboard

**Category:** Brain Teaser / Combinatorics
**Difficulty:** Medium
**Tags:** coloring argument, parity, impossibility proof

## Question

Remove two diagonally opposite corners from an 8x8 chessboard, leaving 62 squares. Can you tile the remaining squares perfectly with 31 dominoes (each covering exactly 2 adjacent squares)?

## Solution

**No, it is impossible.**

**Proof (coloring argument):** On a standard chessboard, opposite corners have the same color (both white or both black). Removing them leaves 30 of one color and 32 of the other.

Every domino covers exactly one black and one white square (since adjacent squares are always different colors). Any perfect tiling requires equal numbers of each color. But 30 != 32.

Therefore, no tiling exists.

## Follow-ups

- Remove any two squares of opposite colors: can you always tile the rest? (Yes -- Gomory's Theorem, proved via Hamiltonian path.)
- How many ways to tile a 2xN board with dominoes? (Fibonacci: F(n) = F(n-1) + F(n-2).)
- Maximum number of non-attacking rooks on 8x8? (8.)
- How many dominoes can you place on the mutilated board? (30, leaving 2 uncovered.)

## Scoring Guide (out of 10)

- Attempts rather than guessing "yes": 1 pt
- Identifies the coloring/parity invariant: 4 pts
- Proves the color imbalance (30 vs 32): 3 pts
- Clean impossibility conclusion: 1 pt
- Discusses Gomory's theorem or generalizations: 1 pt
- Deductions: -4 for claiming it's possible; -2 for no coloring argument
