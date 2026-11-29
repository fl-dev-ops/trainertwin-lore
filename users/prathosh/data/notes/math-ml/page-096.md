---
title: "Mathematical Foundations of ML class notes — page 96"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 96
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\delta_j^L = \frac{\partial \hat{R}}{\partial z_j^L} = \frac{\partial \hat{R}}{\partial a_j^L} \cdot \frac{\partial a_j^L}{\partial z_j^L}$

note $h_\theta(x) = a^L \quad \sigma(z_j^L) = a_j^L$

$\frac{\partial a_j^L}{\partial z_j^L} = \sigma'(z_j^L)$

$\frac{\partial \hat{R}}{\partial a_j^L} = \frac{\partial}{\partial a_j^L} \left[ L(a_j^L, y_j) \right]$ : Can be computed

**To compute $\delta_j^l$ :**

$\delta_j^l = \frac{\partial \hat{R}}{\partial z_j^l} = \sum_i \frac{\partial \hat{R}}{\partial z_i^{l+1}} \frac{\partial z_i^{l+1}}{\partial z_j^l}$

$= \sum_i \delta_i^{l+1} ( \quad )$
