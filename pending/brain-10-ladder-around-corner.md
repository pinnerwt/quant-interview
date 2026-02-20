# Ladder Around a Corner

**Category:** Brain Teaser / Geometric Optimization
**Difficulty:** Hard
**Tags:** calculus, optimization, min-max, geometric reasoning

## Question

A corridor of width 1 meter meets another corridor of width 1 meter at a right angle. What is the length of the longest rigid ladder (straight rod) that can be moved horizontally around the corner?

## Solution

A rod at angle theta touching the inner corner has total length:
**L(theta) = 1/sin(theta) + 1/cos(theta)**

The longest passable rod is the minimum of L(theta) over theta in (0, pi/2) -- the bottleneck angle.

Minimize: dL/dtheta = -cos(theta)/sin^2(theta) + sin(theta)/cos^2(theta) = 0
=> sin^3(theta) = cos^3(theta) => tan(theta) = 1 => **theta = pi/4**

L(pi/4) = sqrt(2) + sqrt(2) = **2*sqrt(2) ~ 2.83 meters**

## Follow-ups

- Different widths a and b? (Answer: (a^{2/3} + b^{2/3})^{3/2}.)
- Can the rod tilt vertically (3D)? (Much harder, leads to the "moving sofa" variants.)
- The moving sofa problem: what's the area of the largest 2D shape that can turn the corner? (Gerver sofa, ~2.2195, conjectured optimal.)
- What if the corridor has a rounded corner?

## Scoring Guide (out of 10)

- Sets up L(theta) = 1/sin + 1/cos: 3 pts
- Correctly identifies minimization (not maximization): 2 pts
- Takes derivative and solves for theta = pi/4: 3 pts
- Gets 2*sqrt(2): 1 pt
- Discusses generalizations: 1 pt
- Deductions: -3 for wrong optimization direction; -2 for algebraic errors
