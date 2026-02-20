# Convexity, Jensen's Inequality, and Gamma Trading

**Category:** Calculus / Mathematical Finance
**Difficulty:** Medium
**Tags:** Jensen's inequality, convexity, gamma, volatility trading

## Question

An option's price is convex in the underlying spot price S. What does convexity imply about the expected option value under uncertain volatility? If realized vol > implied vol, does a long gamma position profit or lose? Why?

## Solution

**Jensen's Inequality:** For convex f and random X: E[f(X)] >= f(E[X]).

Option price is convex in S, so higher variance in S increases expected option value. If realized vol > implied vol, the actual distribution is more spread out than priced.

**Long gamma P&L:** A delta-hedged long option position profits when price moves are large (captured by re-hedging) and loses theta when they're small. The P&L is proportional to:

**(sigma_realized^2 - sigma_implied^2) * Gamma * S^2** integrated over time.

So long gamma profits when realized > implied.

## Follow-ups

- What is "gamma scalping"? (Continuously delta-hedging to monetize realized vs implied vol.)
- Is a put also convex in S? (Yes.)
- When does the convexity argument break down? (Path dependency, discrete hedging, jumps.)
- Relationship between vega and convexity?
- What is the PnL attribution between theta and gamma?

## Scoring Guide (out of 10)

- States Jensen's inequality correctly: 2 pts
- Connects convexity to option pricing: 2 pts
- Explains long gamma profiting from high realized vol: 3 pts
- Writes the gamma P&L formula: 2 pts
- Discusses limitations or follow-ups: 1 pt
- Deductions: -2 for direction error; -1 per missing concept
