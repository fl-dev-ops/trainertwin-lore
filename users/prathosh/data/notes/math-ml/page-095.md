---
title: "Mathematical Foundations of ML class notes — page 95"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 95
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$z_j^l$: pre-activation o/p of neuron j in layer l

$a_j^l$: Activation or output of j^th neuron in the l^th layer.

---

**To compute the gradients.**

suppose $\hat{R}$ denotes the Emp. risk.

we want $\frac{\partial \hat{R}}{\partial w_{jk}^l}$, $\hat{R} = \sum_{i=1}^N L(h_\theta(x_i), y_i)$

Define the "Error" for a single neuron in layer l as follows:

$$
\delta_j^l = \frac{\partial \hat{R}}{\partial z_j^l}
$$

To compute error for the final L^th layer
