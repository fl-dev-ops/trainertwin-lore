---
title: "Mathematical Foundations of ML class notes — page 38"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 38
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

compute $q^{t+1}(z) = P_{\theta^t}(z|x)$

Estimate $F_{\theta}(q^{t+1}) = \mathbb{E}_{q^{t+1}(z)} \log \frac{P_{\theta}(x,z)}{q^{t+1}(z)}$
-> expectation step

Estimate
$\theta^{t+1} \leftarrow \underset{\theta}{\text{argmax}} \left[ F_{\theta}(q^{t+1}) \right]$
-> maximization step

To show EM guarantees
$$l(\theta^{t+1}) \ge l(\theta^t)$$
