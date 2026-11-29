---
title: "Mathematical Foundations of ML class notes — page 138"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 138
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ = \frac{\sum_{i=1}^N \omega_i^m \Pi_{y_i \neq h(x_i)}}{\sum \omega_i^m} $$

$\therefore \sum_{y_i \neq h(x_i)} \omega_i^m = W. \epsilon_m$

$\sum_{y_i = h(x_i)} \omega_i^m = W(1-\epsilon_m)$

Now consider the loss fn,

$e^{-\alpha} \sum_{i: y_i=h(x_i)} \omega_i^m + e^{\alpha} \sum_{i: y_i \neq h(x_i)} \omega_i^m$

$$ L = W \left[ e^{-\alpha} (1-\epsilon_m) + e^{\alpha} . \epsilon_m \right] $$

$\alpha^* = \underset{\alpha}{\text{argmin}} L(\cdot)$

$\frac{\partial L}{\partial \alpha} = 0$

**Boxed:** $\alpha^* = \frac{1}{2} \log \frac{1-\epsilon_m}{\epsilon_m}$
