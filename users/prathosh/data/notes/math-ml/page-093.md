---
title: "Mathematical Foundations of ML class notes — page 93"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 93
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

ERM on Neural Networks.
---
$x \in \mathbb{R}^d \quad y \in \mathbb{R}$
$$ D = \left\{ (x_i, y_i) \right\}_{i=1}^N $$
$$ h_\theta(x) = (W_2 \sigma(W_1 x)) $$
$$ \theta^* = \underset{\theta}{\text{argmin}} \underbrace{\frac{1}{N} \sum_{i=1}^N L(h_\theta(x_i), y_i)}_{\hat{R}(\theta)} $$
for NNs, we use grad. descent
$$ \theta^{t+1} \leftarrow \theta^t - \alpha \nabla_\theta \hat{R}(\theta) $$
**Question**: How to compute $\nabla_\theta \hat{R}(\theta)$ for NNs?

**Sol^n**: Chain rule.
(Error. Back propagation)
