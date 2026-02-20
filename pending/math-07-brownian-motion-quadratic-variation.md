# Brownian Motion and Quadratic Variation

**Category:** Stochastic Processes
**Difficulty:** Hard
**Tags:** Brownian motion, quadratic variation, Ito calculus

## Question

State key properties of standard Brownian motion W_t. Show that its quadratic variation over [0,T] equals T (i.e., sum of (Delta W)^2 converges to T). Why does this matter for Ito calculus?

## Solution

**Properties of standard BM:**
1. W_0 = 0 a.s.
2. Independent increments: W_t - W_s independent of F_s for t > s
3. Gaussian increments: W_t - W_s ~ N(0, t-s)
4. Continuous paths a.s.

**Quadratic variation:**
Q_n = sum_i (W_{t_{i+1}} - W_{t_i})^2
- E[Q_n] = sum Delta t_i = T
- Var(Q_n) = sum 2*(Delta t_i)^2 <= 2 * max(Delta t_i) * T -> 0 as mesh -> 0

So Q_n -> T in L^2. Written: [W,W]_T = T.

**Why it matters:** Smooth functions have zero QV (increments ~ O(dt), squared ~ O(dt^2) -> 0). BM increments ~ O(sqrt(dt)), so squared ~ O(dt) -> nonzero limit. This forces the **(1/2)f''(x)dt Ito correction** in Ito's Lemma, absent in ordinary chain rule.

## Follow-ups

- Does BM have finite first-order variation? (No, it's infinite a.s.)
- QV of general Ito process dX = mu dt + sigma dW? ([X,X]_T = integral sigma^2 dt)
- Connection to realized variance estimation from high-frequency data.
- Why are BM paths nowhere differentiable a.s.?

## Scoring Guide (out of 10)

- States BM properties correctly: 2 pts
- QV convergence proof (E and Var): 3 pts
- Explains the Ito correction consequence: 3 pts
- Discusses finite vs infinite first-order variation: 1 pt
- Applications to finance: 1 pt
- Deductions: -2 for wrong QV limit; -1 per missing property
