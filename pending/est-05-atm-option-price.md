# Estimate an ATM Option Price (Mental BS)

**Category:** Market Estimation / Options
**Difficulty:** Hard
**Tags:** Black-Scholes approximation, options pricing, volatility, mental math

## Question

Without any tools, estimate the price of a 1-month at-the-money call option on a stock trading at $100 with 20% annualized implied volatility.

## Solution

**ATM approximation:** C ~ 0.4 * S * sigma * sqrt(T)

Where 0.4 ~ 1/sqrt(2*pi) (standard normal PDF at 0).

- S = $100, sigma = 0.20, T = 1/12
- sqrt(1/12) ~ 1/3.46 ~ 0.289
- C ~ 0.4 * 100 * 0.20 * 0.289 = 0.4 * 5.77 ~ **$2.31**

**Alternative:** "40% of the 1-standard-deviation move"
- 1-SD move: $100 * 20% * sqrt(1/12) = $5.77
- 40% of that: $2.31

**Exact BS gives ~$2.31-$2.35.** The approximation is excellent for ATM options.

## What Interviewers Test

- Knowledge of the ATM approximation formula (fundamental trading desk tool)
- Ability to compute sqrt(1/12) mentally
- Understanding why 0.4 appears (it's N'(0), the normal PDF at 0)
- Intuition: ~2.3% of spot feels right for 1-month, 20-vol ATM

## Common Mistakes

- Using annual vol without time-adjusting (getting $8 instead of $2.31)
- Forgetting the 0.4 factor (getting $5.77 = the 1-SD move, not the option price)
- Thinking 20% * $100 = $20 is the option price

## Scoring Guide (out of 10)

- Knows the ATM approximation: 3 pts
- Computes sqrt(1/12) correctly: 2 pts
- Gets within 20% of $2.31: 3 pts
- Explains the 0.4 factor: 1 pt
- Sanity checks the answer: 1 pt
- Deductions: -3 for no time adjustment; -2 for missing 0.4 factor
