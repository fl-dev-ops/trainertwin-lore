---
title: "Mathematical Foundations of ML class notes — page 128"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 128
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

The final prediction:
$$ \hat{y}_{bag} = \frac{1}{B} \sum_{b=1}^{B} h_b(x) $$

---

**The Variance**

suppose $Z_i$ represent a Rv, corresponding to the prediction of the $i^{th}$ hypothesis on a given datapoint.

Since all the hypo. are trained on the data sampled from a given distribution we assume $Z_1 \dots Z_B$ to be identically distributed.

$\therefore Var(Z_i) = \sigma^2$ for all $i$.

since $Z_i$ & $Z_j$ are not stat. independent
$$ corr(Z_i, Z_j) = \rho \quad \forall i \neq j $$
$$ corr() = \frac{Covariance}{\sigma_i \sigma_j} $$
