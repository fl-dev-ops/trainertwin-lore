---
title: "Mathematical Foundations of ML class notes — page 87"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 87
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Formulating the Dual**

$q(\mu, d) = \inf_{w, b, \xi} L(w, b, \xi, \mu, d)$

$\sum y_i b = 0$

observe that L has a term
$\sum_i (C - \mu_i - d_i) \xi_i$, that needs
to be made zero to avoid the trivial soln.

$\Rightarrow \mu_i + d_i = C$.

**Dual problem** :

$\max_{\mu, d} \quad \sum_i \mu_i - \frac{1}{2} \sum_i \sum_j y_i y_j \mu_i \mu_j x_i^T x_j$

s.t $\mu_i \ge 0$
$d_i \ge 0$ and $C = \mu_i + d_i$

To take out $d_i$, modify the constraint
as $0 \le \mu_i \le C$.

$\max_{\mu} \quad \sum_i \mu_i - \frac{1}{2} \sum_i \sum_j y_i y_j \mu_i \mu_j x_i^T x_j$

s.t $\mu_i \ge 0$,
$0 \le \mu_i \le C$.
