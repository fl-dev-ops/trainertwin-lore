---
title: "Mathematical Foundations of ML class notes — page 82"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 82
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

To find $\mu_i^*$, we solve the dual problem

**Duality of optimization**:
$$L(W, \mu) = \frac{W^T W}{2} + \sum_{i=1}^{n} \left[ 1 - y_i(W^T x_i + b) \right] \mu_i$$

Define a Dual function $q: \mathbb{R}^n \to \mathbb{R}$
$$q(\mu) = \inf_W L(W, \mu)$$
$\to$ greatest lower bound.

Construct the Dual optimization problem as follows:
$$\max_\mu q(\mu)$$
$$s.t \quad \mu_i \ge 0 \quad \forall i$$

**primal-dual relationship**:
$W^*, \mu^*$ are optimizers for primal & dual respectively if
