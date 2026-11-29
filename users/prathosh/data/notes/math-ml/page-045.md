---
title: "Mathematical Foundations of ML class notes — page 45"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 45
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \sum_{j=1}^{M} \left[ \log \frac{P_{\theta}(x|z) P_{\theta}(z)}{P_{\theta^t}(z|x)} \right] P_{\theta^t}(z=j|x)$

$F_{\theta}(q^{t+1}) = \sum_{j=1}^{M} \log \left[ \frac{N(x; \mu_j, \Sigma_j) \cdot \alpha_j}{(\text{denom})} \right] P_{\theta^t}(z=j|x)$

$\mu_j^{t+1} = \underset{\mu_j}{\text{argmax}} \ F_{\theta}(q^{t+1})$
