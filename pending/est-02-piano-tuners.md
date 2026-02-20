# How Many Piano Tuners in Chicago?

**Category:** Fermi Estimation / Classic
**Difficulty:** Easy-Medium
**Tags:** Fermi, supply-demand, decomposition

## Question

How many piano tuners are there in Chicago?

## Solution Approach

**Demand side:**
- Chicago population: ~2.7M, ~1M households
- ~1 in 20 households has a piano: ~50,000
- Institutional pianos (schools, churches, bars): ~10,000
- Total: ~60,000 pianos
- Tuning frequency: ~1.5x/year => 90,000 tunings/year

**Supply side:**
- A tuner works ~250 days/year, ~4 pianos/day (2 hrs each with travel)
- Capacity: ~1,000 tunings/year per tuner

**Answer: 90,000 / 1,000 ~ 90 tuners** (actual: ~50-150)

## What Interviewers Test

- Breaking an unknowable number into a product of estimable quantities
- Making explicit assumptions
- Supply/demand equilibrium reasoning
- Sanity check: "90 in a city of 2.7M feels plausible"

## Common Mistakes

- Estimating directly ("maybe 0.001% of people are piano tuners")
- Forgetting institutional pianos
- Underestimating time per tuning (saying 20/day)
- No sanity check

## Scoring Guide (out of 10)

- Structured demand-side estimation: 3 pts
- Supply-side capacity reasoning: 3 pts
- Within 3x of ~100: 2 pts
- Sanity check and clear assumptions: 2 pts
- Deductions: -3 for no structure; -1 per missing component
