# 100 Prisoners and Hats (Parity Strategy)

**Category:** Brain Teaser / Coordination
**Difficulty:** Hard
**Tags:** parity, information theory, coordination, modular arithmetic

## Question

100 prisoners line up single file. Each gets a red or blue hat (random). Each can see all hats in front but not their own or behind. Starting from the back, each must guess their hat color aloud (all can hear). They can strategize in advance. What strategy guarantees at least 99 correct guesses?

## Solution

**Strategy:** Prisoner 100 (back of line) counts the red hats he sees. If even, he says "red"; if odd, he says "blue". He has a 50% chance of being right.

**Why it works:** Prisoner 99 knows the parity of red hats in positions 1-99 (from P100's call) and can see positions 1-98. He deduces his own hat to maintain parity. Each subsequent prisoner tracks the running parity from all prior guesses + what they see, deducing their own color with certainty.

**Result:** 99 prisoners guaranteed correct. P100 correct 50% of the time. Expected: 99.5 survivors.

## Follow-ups

- What if guesses are simultaneous (no one hears others)? (Can't beat 50% each.)
- What if 3 colors? (Use modular arithmetic mod 3 -- still saves 99.)
- What if k colors? (Mod k parity -- P100 encodes sum mod k.)
- What if the line is infinite? (Requires Axiom of Choice; non-constructive.)
- What if prisoners can only say "red" or "blue" (not encode other info)?

## Scoring Guide (out of 10)

- Identifies parity as the key tool: 3 pts
- Describes P100's sacrifice correctly: 2 pts
- Explains how P99 deduces from parity: 3 pts
- Shows the chain works for all prisoners: 1 pt
- Generalizes to k colors: 1 pt
- Deductions: -3 for no parity insight; -1 per logical gap
