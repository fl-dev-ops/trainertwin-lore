---
title: "Mathematical Foundations of ML class notes — page 81"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 81
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$L(w, \mu, b) = \frac{w^T w}{2} + \sum_{i=1}^{n} \left[ 1 - y_i(w^T x_i + b) \right] \mu_i$

**KKT for the above problem:**
a) $\nabla_w L(w; \mu^*) = 0$

b) $\mu_j^* \ge 0$

c) $\mu_j^* \left( 1 - y_j(w^T x_j + b) \right) = 0$

a) $\nabla_w L = 0 \Rightarrow$ **Boxed:** $w^* = \sum_{i=1}^{n} \mu_i y_i x_i$

$\nabla_b L = 0 \Rightarrow \sum_{i=1}^{n} \mu_i^* y_i = 0$

b) $\mu_i \ge 0 \quad \forall \ i$

Define $S = \{ x_i : \mu_i^* > 0 \}$

$\Rightarrow w^* = \sum_S \mu_i^* y_i x_i$

To get $w^*$, we need the optimal lag. multipliers $\mu_i^*$.
