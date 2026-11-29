---
title: "Mathematical Foundations of ML class notes — page 80"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 80
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

& they are parallel to $W^Tx+b=0$

Consider the distance (perp.) b/w the margins: $\frac{2}{||W||}$

one criteria for optimality of $g(x)$ is that $\frac{2}{||W||}$ has to be maximized.

Mathematically,

$$
\min_W \frac{||W||^2}{2}
$$

s.t $(W^Tx_i+b)y_i \ge 1 \quad \forall i$
$[1-(W^Tx_i+b)y_i] \le 0$

The above problem is a constrained optimization problem, with Convex cost & linear constraints.

**Solve the above via KKT optimizations.**

Define Lagrangian for the above problem:
