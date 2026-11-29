---
title: "Mathematical Foundations of ML class notes — page 105"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 105
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Vanishing gradients in RNNs.

At each time step t,
$$ z_t = W_1 h_{t-1} + W_2 x_t $$
$$ h_t = \sigma(z_t) $$

Suppose $L_T$ be the loss at time T.
$$ \frac{\partial L_T}{\partial h_t} = \frac{\partial L_T}{\partial h_T} \frac{\partial h_T}{\partial h_t} $$

Consider $\frac{\partial h_T}{\partial h_t} = \prod_{k=t}^{T-1} \frac{\partial h_{k+1}}{\partial h_k}$

Consider
$$ \frac{\partial h_{k+1}}{\partial h_k} $$

we have $h_{k+1} = \sigma(W_1 h_k + W_2 x_{k+1})$
$$ \frac{\partial h_{k+1}}{\partial h_k} = diag(\sigma'(z_{k+1})) W_1. $$
