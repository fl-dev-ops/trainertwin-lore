---
title: "Mathematical Foundations of ML class notes — page 86"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 86
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

unconstrained slack may lead to a trivial solution (for e.g $w=0$)

∴ solve a constrained version,

$$
\min_{w, \xi} \frac{1}{2} w^T w + C \sum_{i=1}^n \xi_i
$$

s.t $y_i(w^T x_i + b) \ge 1 - \xi_i \quad \forall i$

$$
\xi_i \ge 0.
$$

$$
L(w, b, \xi, \mu, \lambda) = \frac{1}{2} w^T w + C \sum_{i=1}^n \xi_i + \sum_i \mu_i (1 - \xi_i - y_i(w^T x_i + b)) - \sum_i \lambda_i \xi_i
$$

KKT for the above problem:

i) $\nabla_w L = 0 \Rightarrow w^* = \sum_i \mu_i y_i x_i$
ii) $\nabla_b L = 0 \Rightarrow \sum_i \mu_i^* y_i = 0$
iii) $\nabla_\xi L = 0 \Rightarrow \mu_i^* + \lambda_i^* = C$
iv) $\mu_i (1 - \xi_i - y_i(w^T x_i + b)) = 0$ &
$\lambda_i \xi_i = 0 \quad \forall i$
