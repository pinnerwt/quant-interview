# The Coin Game (Nim)

**Category:** Brain Teaser / Game Theory
**Difficulty:** Medium
**Tags:** Nim, backward induction, modular arithmetic, Sprague-Grundy

## Question

25 coins on a table. Two players alternate turns, taking 1, 2, or 3 coins each turn. The player who takes the last coin wins. Do you want to go first or second? What is your strategy?

## Solution

Work backward: multiples of 4 are losing positions (for the player to move).

- 0 coins: lose (can't move). 1-3: win (take all). 4: lose (leave 1-3 for opponent).
- Pattern: 4, 8, 12, 16, 20, 24 are losing positions.

25 = 6*4 + 1. Not a multiple of 4, so **go first**.

**Strategy:** Take 1 coin (leaving 24 = 6*4). Then always take (4 - opponent's take) to keep leaving multiples of 4. Sequence: 24 -> 20 -> 16 -> 12 -> 8 -> 4 -> 0. Opponent loses.

## Follow-ups

- What if taking the last coin loses (misere Nim)? (Strategy flips near the end.)
- What if you can take 1 or 2 (not 3)? (Multiples of 3 are losing.)
- General: take 1 to k coins? (Multiples of k+1 are losing.)
- Multiple piles? (XOR of pile sizes: Sprague-Grundy theorem.)
- 30 coins, take 1-5? (Multiples of 6 lose. 30 is a multiple of 6 -- go second.)

## Scoring Guide (out of 10)

- Backward induction approach: 2 pts
- Identifies multiples of 4 as losing positions: 3 pts
- Correct answer (go first, take 1): 2 pts
- States the mirroring strategy: 2 pts
- Generalizes (k+1 rule, Sprague-Grundy): 1 pt
- Deductions: -2 for wrong direction; -1 per missed generalization
