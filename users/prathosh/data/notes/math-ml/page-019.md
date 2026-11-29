---
title: "Mathematical Foundations of ML class notes — page 19"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 19
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\theta^* = \underset{\theta}{\operatorname{argmin}} -\frac{1}{N} \sum_{i=1}^{N} \log P_{\theta}(y_i|x_i)
$$
$$
\propto \underset{\theta}{\operatorname{argmin}} -\sum_{i=1}^{N} \log \exp \left[ -(y_i - h_\theta(x_i))^2 \right]
$$
$$
\theta^* \propto \underset{\theta}{\operatorname{argmin}} \sum_{i=1}^{N} \left[ y_i - h_\theta(x_i) \right]^2
$$
