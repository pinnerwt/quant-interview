# Martingales and Optional Stopping Theorem

**Category:** Stochastic Processes
**Difficulty:** Hard
**Tags:** martingale, optional stopping, random walk, hitting time

## Question

A fair coin is flipped repeatedly. Let X_n = S_n^2 - n where S_n is the symmetric random walk (S_0 = 0, steps +/-1 with equal probability). Show X_n is a martingale. Use the optional stopping theorem to compute the expected hitting time of {-a, b}.

## Solution

**Martingale proof:**
E[X_{n+1} | F_n] = E[S_{n+1}^2 | F_n] - (n+1)
= E[(S_n + xi)^2 | F_n] - (n+1)  where xi = +/-1 equally likely
= S_n^2 + 2*S_n*E[xi] + E[xi^2] - n - 1
= S_n^2 + 0 + 1 - n - 1 = S_n^2 - n = X_n  [Confirmed]

**Expected hitting time via OST:**
Let T = hitting time of {-a, b}. By OST: E[X_T] = X_0 = 0.

E[S_T^2] = E[T]

From S_n martingale: E[S_T] = 0, so -a*p + b*(1-p) = 0, giving p = b/(a+b).

E[S_T^2] = a^2 * b/(a+b) + b^2 * a/(a+b) = ab(a+b)/(a+b) = **ab**

Therefore **E[T] = ab**.

## Follow-ups

- What conditions does OST require? (T a.s. finite + uniform integrability or bounded T.)
- What if the walk is asymmetric (p != 1/2)?
- Continuous analog: Brownian motion hitting times.
- Higher moments of T?

## Scoring Guide (out of 10)

- Proves X_n is a martingale: 3 pts
- Correctly applies OST: 3 pts
- Derives E[T] = ab: 3 pts
- Discusses OST conditions: 1 pt
- Deductions: -2 for incorrect martingale proof; -1 for OST condition omission
