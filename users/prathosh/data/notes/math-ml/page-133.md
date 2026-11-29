---
title: "Mathematical Foundations of ML class notes — page 133"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 133
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**The Gradient Boosting Algorithm**

Given a dataset D,

start by creating B datasets (sampling with replacement)

for m=1 to B-1 do:

$H_m(x) = H_{m-1}(x) + \alpha h_m(x)$

Compute $-g_i^m = - \left[ \frac{\partial L(y_i, H(x_i))}{\partial H(x_i)} \right]_{H=H_{m-1}}$
$\qquad \searrow residual$

Train $h_m(x)$ by regressing over $g^m$

get $H_m(x) = H_{m-1}(x) + \alpha h_m(x)$

End For.
