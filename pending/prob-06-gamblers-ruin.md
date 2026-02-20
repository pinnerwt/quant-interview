# Gambler's Ruin / Drunk Man on a Cliff

**Category:** Random Walk / Probability
**Difficulty:** Medium
**Tags:** random walk, absorbing barrier, gambler's ruin, asymmetric walk

## Question

A drunk man stands 3 steps from a cliff. At each step he moves toward the cliff with probability 1/3 and away with probability 2/3. What is the probability he eventually falls off?

## Solution

For an asymmetric random walk with p = P(toward cliff) = 1/3 < 1/2, starting at distance k = 3 from an absorbing barrier at 0 (and no upper barrier):

P(ruin from distance k) = (p/q)^k = (1/2)^3 = **1/8**

Where q = 1-p = 2/3.

## Follow-ups

- What if p = q = 1/2 (symmetric walk)? P(ruin) = 1 (certain, by recurrence of 1D random walk).
- What if there is a second absorbing barrier at distance N? P(ruin | start=k) = ((q/p)^k - (q/p)^N) / (1 - (q/p)^N) for p != q.
- What is the expected time to absorption?
- Multi-dimensional walks: 2D is recurrent, 3D is transient.
- Connection to Gambler's Ruin in trading: ruin probability with finite bankroll.

## Scoring Guide (out of 10)

- Identifies this as a random walk / gambler's ruin problem: 2 pts
- Sets up the recurrence or applies the formula correctly: 3 pts
- Gets the correct answer 1/8: 3 pts
- Discusses symmetric case or boundary variants: 2 pts
- Deductions: -2 if confuses p and q; -1 per missed edge case
