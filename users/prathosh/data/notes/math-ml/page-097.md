---
title: "Mathematical Foundations of ML class notes — page 97"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 97
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consider
$$ \frac{\partial z_i^{l+1}}{\partial z_j^l} $$

$$ z_i^{l+1} = \sum_j W_{ij}^{l+1} a_j^l + b_i^{l+1} $$

$$ z_i^{l+1} = \sum_j W_{ij}^{(l+1)} \sigma(z_j^l) + b_i^{(l+1)} $$

$$ \frac{\partial z_i^{l+1}}{\partial z_j^l} = W_{ij}^{(l+1)} \sigma'(z_j^l) $$

$$ \Rightarrow $$
**Boxed:** $$ \delta_j^l = \sum_i \delta_i^{l+1} \cdot W_{ij}^{l+1} \sigma'(z_j^l) $$

Error in layer l, gets propagated backwards via the weights. & hence the name.
