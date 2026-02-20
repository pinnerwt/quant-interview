# Black-Scholes PDE Intuition

**Category:** Options Pricing / Mathematical Finance
**Difficulty:** Hard
**Tags:** Black-Scholes, risk-neutral pricing, delta hedging, PDE

## Question

Without deriving the full PDE, explain intuitively why the Black-Scholes price of a European call does not depend on the drift mu of the underlying. Then state the Black-Scholes PDE and boundary condition.

## Solution

**Key insight:** By continuously delta-hedging, one constructs a locally riskless portfolio. In a no-arbitrage world, it earns rate r. The drift mu cancels in the replication: whether the stock drifts at 5% or 15%, the hedge adjusts continuously. This leads to the **risk-neutral measure** Q under which S grows at rate r.

**Black-Scholes PDE:**
dV/dt + (1/2)*sigma^2*S^2*(d^2V/dS^2) + r*S*(dV/dS) - r*V = 0

**Boundary:** V(S, T) = max(S - K, 0)

**Solution:** C = S*N(d1) - K*exp(-rT)*N(d2)
- d1 = [log(S/K) + (r + sigma^2/2)T] / (sigma*sqrt(T))
- d2 = d1 - sigma*sqrt(T)

## Follow-ups

- What happens as sigma -> 0? (Price -> discounted intrinsic value.)
- What happens as T -> 0? (Price -> payoff.)
- What breaks in practice? (Constant sigma, continuous trading, no costs, no jumps.)
- How does put-call parity serve as a sanity check?
- Why does the PDE look like the heat equation? What is the transformation?

## Scoring Guide (out of 10)

- Explains mu-independence via hedging/risk-neutrality: 3 pts
- States the PDE correctly: 3 pts
- Correct boundary condition: 1 pt
- States the BS formula: 2 pts
- Discusses limitations: 1 pt
- Deductions: -3 for no risk-neutral intuition; -1 per formula error
