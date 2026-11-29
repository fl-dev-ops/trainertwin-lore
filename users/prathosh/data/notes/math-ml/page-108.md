---
title: "Mathematical Foundations of ML class notes — page 108"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 108
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

= $diag(\alpha_t) + \mathcal{E}_t(W_1, W_2)$

$$ \frac{\partial h_T}{\partial h_t} = \prod_{k=t}^{T-1} (diag(\alpha_{k+1}) + \mathcal{E}_{k+1}) $$

$$ ||\frac{\partial h_T}{\partial h_t}|| \leq \prod_{k=t}^{T-1} (I) = 1. $$

$$ y = x + F(x) $$
$\therefore$ Residual / skip connection

[Diagram: A skip connection where the input `x` is added to the output of a series of transformations, resulting in `y`.]
