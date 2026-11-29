---
title: "Deep Generative Models (GenAI, IITM) class notes — page 119"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 119
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Causal Masking | Causal Attention**

Recall, in an AR-model,
$X_t$ depends on $x_1...x_{t-1}$

$\therefore$ to ensure that $X_t$ depends on the previous tokens & not on the future tokens, the attention mechanism has to be modified.

Define a mask matrix, $M \in \mathbb{R}^{T \times T}$
$$ M_{ij} = \begin{cases} 0 & \text{if } j \le i \\ -\infty & \text{if } j > i \end{cases} $$

with M, the attention weights are modified as follows:
$$ A_m = \text{Softmax} \left( \frac{qK^T}{\sqrt{d_k}} + M \right) $$
[An arrow points from the "+ M" term to the text "element-wise matrix addition"]

the element in $A_m$, corresponding to the future tokens are put to zero, via the M-addition.
