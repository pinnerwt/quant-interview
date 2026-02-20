# Monty Hall Problem with Generalizations

**Category:** Conditional Probability / Bayes Theorem
**Difficulty:** Easy-Medium
**Tags:** bayes theorem, conditional probability, information update

## Question

There are 3 doors. Behind one is a car, behind the others are goats. You pick door 1. Monty (who knows what's behind each door) opens door 3, revealing a goat. Should you switch? What is the probability of winning if you switch?

## Solution

Switching wins with probability **2/3**.

By Bayes' Theorem:
P(car at door 2 | Monty opens 3) = P(Monty opens 3 | car at 2) * P(car at 2) / P(Monty opens 3)
= (1)(1/3) / (1/2) = 2/3

Key insight: Monty's action provides information. Your initial pick had 1/3 chance; that doesn't change. The remaining 2/3 collapses to the one unopened door.

## Follow-ups

- What if Monty opens a door randomly (not always a goat)? (Switching gives no advantage: 50/50.)
- Generalize to N doors: Monty opens one goat door. Switching wins (N-1)/(N*(N-2))?
  - Actually, with N doors and Monty opening 1 goat door: switching to a specific other door gives 1/(N-1), but switching at random among N-2 gives (N-1)/(N*(N-2)).
- What if Monty opens k doors? Switching probability = (N-1)/(N*(N-k-1)).
- What if you don't know whether Monty is strategic?

## Scoring Guide (out of 10)

- Correct answer (switch, 2/3): 3 pts
- Rigorous Bayesian reasoning: 3 pts
- Handles the "random Monty" variant: 2 pts
- Generalizes to N doors: 2 pts
- Deductions: -2 for incorrect intuitive reasoning; -1 per missed variant
