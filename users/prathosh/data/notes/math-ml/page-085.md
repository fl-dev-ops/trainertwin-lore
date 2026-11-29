---
title: "Mathematical Foundations of ML class notes — page 85"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 85
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

from one of the KKT Cond

$$ \mu_i^* \left[ 1 - y_i(w^T x_i + b) \right] = 0 $$

for support vectors,

$$ y_i(w^T x_i + b) = 1. $$

---

**SVM for not linear-seperable case**

$$ \Rightarrow \nexists w \text{ s.t } y_i(w^T x_i + b) > 1 \forall i $$

Introduce another variable into optimization that quantifies the extent of mis-classification.

The original problem:
$$ \min_w \frac{1}{2} w^T w $$
s.t $y_i(w^T x_i + b) > 1 - \xi_i$
$\qquad \hookrightarrow$ slack variable
