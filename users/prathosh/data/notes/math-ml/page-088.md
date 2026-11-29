---
title: "Mathematical Foundations of ML class notes — page 88"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 88
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**SVM with the Kernel functions.**

Define a function $\phi: \mathbb{R}^d \rightarrow \mathbb{R}^{d'}$
typically $d' \gg d$

with this, the dual fn. to be solved will be

$$ \max_{\mu} \sum_i \mu_i - \frac{1}{2} \sum_i \sum_j \mu_i \mu_j y_i y_j \phi(x_i)^T \phi(x_j) $$
$$ s.t \quad 0 \le \mu_i \le C $$

Suppose $\exists$ a function k:
$$ K: \mathbb{R}^d \times \mathbb{R}^d \rightarrow \mathbb{R} \quad s.t $$
$$ K(x_i, x_j) = \phi(x_i)^T \phi(x_j) \quad \forall i, j. $$
$\hookrightarrow$ kernel function.

The SVM dual problem will be now
$$ \sum_i \mu_i - \frac{1}{2} \sum_i \sum_j \mu_i \mu_j y_i y_j k(x_i, x_j) $$
