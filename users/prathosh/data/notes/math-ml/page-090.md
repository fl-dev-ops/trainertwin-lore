---
title: "Mathematical Foundations of ML class notes — page 90"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 90
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**SVM as Regularized ERM**

$$ \min_{w, b, \xi} \frac{1}{2} w^T w + C \sum \xi_i $$
$$ s.t \ y_i(w^T x_i + b) \ge 1 - \xi_i $$
$$ \xi_i \ge 0 $$

Given any $w$ & $b$, $\xi_i$ has to satisfy,
$$ \xi_i \ge \max \left(0, 1 - y_i(w^T x_i + b)\right) $$

$$ \min_{w,b} \frac{1}{2} w^T w + C \sum_{i=1}^n \max \left(0, 1 - y_i(w^T x_i + b)\right) $$
$$ \Omega(w) + C \sum L(h(x_i), y_i) $$

$$ L(h(x), y) = \max \left(0, 1 - y_i h(x_i)\right) $$
$$ \hookrightarrow \text{hinge-loss.} $$
