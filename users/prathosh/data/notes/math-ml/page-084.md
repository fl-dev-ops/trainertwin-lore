---
title: "Mathematical Foundations of ML class notes — page 84"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 84
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Dual optimization problem** :

$$
\max_\mu \quad \sum_i \mu_i - \frac{1}{2} \sum_i \sum_j \mu_i \mu_j y_i y_j x_i^T x_j
$$
s.t $\mu_i \ge 0$
$$
\sum_i y_i \mu_i = 0
$$

The above problem is quadratic in $\mu$ with linear constraints.

Use standard QP solvers
for instance Sequential Min. opti
(SMO)

libsvm

once $\mu^*$ are obtained,
find

$$
w^* = \sum_S y_i \mu_i^* x_i
$$

Support vectors are those datapoints
for which $\mu_i^* > 0$
