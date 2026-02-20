# Ito's Lemma Application

**Category:** Stochastic Calculus
**Difficulty:** Medium
**Tags:** Ito's lemma, GBM, lognormal, stochastic calculus

## Question

Let S_t follow geometric Brownian motion: dS_t = mu * S_t dt + sigma * S_t dW_t. Using Ito's Lemma, derive the SDE for X_t = log(S_t). What does this tell you about the distribution of S_T?

## Solution

Apply Ito's Lemma with f(S) = log(S):
- df = (1/S) dS + (1/2)(-1/S^2)(dS)^2
- (dS)^2 = sigma^2 * S^2 * dt (Ito's rule: dW^2 = dt)
- d(log S_t) = (mu - sigma^2/2) dt + sigma dW_t

Integrating:
log(S_T) = log(S_0) + (mu - sigma^2/2)T + sigma * W_T

So **log(S_T) ~ Normal(log(S_0) + (mu - sigma^2/2)T, sigma^2 T)**, meaning S_T is lognormally distributed.

The drift correction -sigma^2/2 is the Ito correction -- the key distinction from ordinary calculus.

## Follow-ups

- Why is E[S_T] = S_0 * exp(mu*T) yet E[log S_T] uses mu - sigma^2/2? (Jensen's inequality: log is concave.)
- What if sigma is stochastic? (Stochastic vol models; Ito's Lemma still applies with extra terms.)
- Is log(S_t) a martingale when mu = 0? (Yes.)
- What is the Stratonovich interpretation and how does it differ?

## Scoring Guide (out of 10)

- Correctly applies Ito's Lemma: 3 pts
- Computes (dS)^2 correctly: 2 pts
- Derives the lognormal result: 3 pts
- Explains the sigma^2/2 correction: 1 pt
- Discusses follow-ups: 1 pt
- Deductions: -3 for missing Ito correction; -1 per algebraic error
