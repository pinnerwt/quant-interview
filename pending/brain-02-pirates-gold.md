# Pirates and Gold Coins

**Category:** Brain Teaser / Backward Induction
**Difficulty:** Medium
**Tags:** backward induction, game theory, rational agents

## Question

Five pirates (ranked 1-5, 5 most senior) divide 100 gold coins. The most senior proposes a split; all vote; if >= 50% vote yes, it's enacted. Otherwise the proposer is thrown overboard and the next proposes. Pirates are perfectly rational, prefer more gold, prefer survival above all, and prefer to see others die if indifferent. What does Pirate 5 propose?

## Solution

Work backward:

- **2 pirates (1,2):** Pirate 2 takes all 100. His own vote = 50% = passes. P1 gets 0.
- **3 pirates (1,2,3):** P3 needs 2/3 votes. P1 gets 0 if rejected, so offer P1 just 1 coin. **{P3:99, P2:0, P1:1}**.
- **4 pirates (1,2,3,4):** P4 needs 2/4 votes. P2 gets 0 in 3-pirate case. **{P4:99, P3:0, P2:1, P1:0}**.
- **5 pirates:** P5 needs 3/5 votes. P1 and P3 get 0 in 4-pirate case. **{P5:98, P4:0, P3:1, P2:0, P1:1}**.

## Follow-ups

- What if there are 200 pirates and 100 coins?
- What if pirates break ties by killing (not accepting)?
- 6 pirates? (P6 proposes {97, 0, 1, 0, 1, 0} or {97, 0, 1, 2, 0, 0} depending on tie-breaking.)
- What if communication is allowed before voting?

## Scoring Guide (out of 10)

- Identifies backward induction as the method: 2 pts
- Correctly solves 2-pirate base case: 2 pts
- Correctly builds up to 5-pirate solution: 4 pts
- Gets {98, 0, 1, 0, 1}: 1 pt
- Generalizes or handles variants: 1 pt
- Deductions: -2 for wrong base case; -1 per incorrect step
