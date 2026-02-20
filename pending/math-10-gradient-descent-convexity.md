# Gradient Descent and Convex Optimization

**Category:** Calculus / Optimization
**Difficulty:** Medium-Hard
**Tags:** gradient descent, convergence rate, condition number, convexity

## Question

For a strongly convex, twice-differentiable f: R^n -> R, state the convergence condition on step size alpha for gradient descent. What is the optimal step size and convergence rate? How does the Hessian's condition number affect convergence?

## Solution

**Update:** x_{k+1} = x_k - alpha * grad f(x_k)

**Hessian bounds:** m*I <= H(x) <= L*I where m > 0 (strong convexity), L (smoothness).

**Convergence condition:** alpha < 2/L

**Optimal fixed step:** alpha* = 2/(m + L)

**Convergence rate:**
||x_k - x*||^2 <= ((kappa - 1)/(kappa + 1))^{2k} * ||x_0 - x*||^2

where **kappa = L/m** is the condition number.

Large kappa => rho = (kappa-1)/(kappa+1) ~ 1 => very slow convergence. This motivates:
- **Preconditioning** (Newton's method uses H^{-1}, achieving quadratic convergence)
- **Nesterov momentum** (improves rate from rho to sqrt(rho))

## Follow-ups

- Convex but not strongly convex (m=0): convergence slows to O(1/k).
- Why does Newton converge quadratically near the optimum?
- SGD: trade-off of convergence rate vs computation per step.
- L-BFGS as practical quasi-Newton method.
- Connection to regularization (adding lambda*I to Hessian).

## Scoring Guide (out of 10)

- Convergence condition alpha < 2/L: 2 pts
- Optimal step size derivation: 2 pts
- Condition number and its effect: 3 pts
- Discusses Newton/momentum improvements: 2 pts
- Handles non-strongly-convex case: 1 pt
- Deductions: -2 for wrong convergence condition; -1 per missed concept
