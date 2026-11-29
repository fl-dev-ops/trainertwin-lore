---
title: "Mathematical Foundations of ML class notes — page 83"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 83
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

i) $w^*$ & $\mu^*$ are feasible for primal & dual respectively.

ii) $L(w^*, \mu^*) = \min_w L(w, \mu^*)$

The Dual function:
$$ q(\mu) = \inf_{w,b} \left\{ \frac{1}{2} w^T w + \sum_{i=1}^n \mu_i (1 - y_i(w^T x_i + b)) \right\} $$

Observe the term $\sum_i \mu_i y_i b_i$, which can drive the inf. to $-\infty$.

$\therefore$ Solve a constrained version, by forcing $\sum_i \mu_i y_i = 0$

To solve the problem, substitute
$$ w^* = \sum_{i \in S} \mu_i y_i x_i \quad b^* = ? \quad (H.W) $$

$$ q(\mu) = \sum_{i=1}^n \mu_i - \frac{1}{2} \sum_i \sum_j \mu_i y_i \mu_j y_j x_i^T x_j $$

In the dual problem, the data $x$ only appears as inner products.
