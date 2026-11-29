---
title: "Mathematical Foundations of ML class notes — page 98"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 98
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

To compute $\frac{\partial \hat{R}}{\partial \omega_{jk}^l}$

$$ \frac{\partial \hat{R}}{\partial \omega_{jk}^l} = \frac{\partial \hat{R}}{\partial z_j^l} \cdot \frac{\partial z_j^l}{\partial \omega_{jk}^l} $$

$$ = \delta_j^l \cdot a_k^{l-1} $$

computed via back. prop $\leftarrow$ $\rightarrow$ compute via forward prop.

[Diagram illustrating forward propagation (right arrow, labeled "Forward prop to compute $a^l$") and back propagation (left arrow, resulting in "Back prop to obtain $\frac{\partial \hat{R}}{\partial w}$") through layers labeled $W_1, W_2, W_3$. The process starts with input $x$ and computes $a^l=h_0(x)$.]

To get one grad. step
