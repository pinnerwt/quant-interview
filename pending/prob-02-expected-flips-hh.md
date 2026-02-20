# Expected Number of Flips to Get HH

**Category:** Expected Value / Markov Chains
**Difficulty:** Medium
**Tags:** markov chain, state machine, expected value, recursive equations

## Question

You flip a fair coin repeatedly. What is the expected number of flips to see two consecutive heads (HH)?

## Solution

Set up states: Start (S), one head observed (H), done (HH).

- Let E = expected flips from S, A = expected flips from state H.
- E = 1 + (1/2)A + (1/2)E
- A = 1 + (1/2)(0) + (1/2)E

Solving:
- From second equation: A = 1 + E/2
- Substituting: E/2 = 1 + (1/2)(1 + E/2) = 3/2 + E/4
- E/4 = 3/2 => **E = 6**

## Follow-ups

- What about HT instead of HH? (Answer: 4, no wasted prefix overlap.)
- What about HTH? (Leads to Conway's leading number method.)
- General formula for n consecutive heads? (E = 2^{n+1} - 2 for fair coin.)
- What if the coin is biased with P(H) = p?

## Scoring Guide (out of 10)

- Identifies the Markov chain approach and states: 3 pts
- Sets up the equations correctly: 3 pts
- Solves to get E = 6: 2 pts
- Discusses HT vs HH difference or generalizes: 2 pts
- Deductions: -2 if no state-based reasoning; -1 per unconsidered follow-up when prompted
