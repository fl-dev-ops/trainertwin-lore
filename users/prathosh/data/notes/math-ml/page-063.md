---
title: "Mathematical Foundations of ML class notes — page 63"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 63
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Tell convergence do:

$\theta^{t+1} \leftarrow \theta^t - \alpha \nabla_{\theta} \hat{R}(\theta), \vec{\nabla}_{\theta} \hat{R}(\theta) \in \mathbb{R}^p$

Cross-Entropy loss
$h_{\theta}(x), y \in \{0, 1\}^k$

$L_c(h_{\theta}(x), y) = -\sum_k y_k \log h_{\theta}(x)$
