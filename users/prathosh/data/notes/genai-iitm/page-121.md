---
title: "Deep Generative Models (GenAI, IITM) class notes — page 121"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 121
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Here, $W_j^q, W_j^k, W_j^v$ & $W^c$ are learned for $j=1,2,...,h$.

***

We have obtained $Z \in \mathbb{R}^{T \times d_m}$, which is a representation of data given by the multihead attention.

**Fully connected layer(s)**:

For each of the position j in the sequence, let $z_j$ be the $j^{th}$ token, $z_j \in \mathbb{R}^{d_m}$

$$FCL(z_j) = [\sigma(z_j W_1 + b_1)] W_2 + b_2$$

where $\sigma()$ is a non-linearity (Relu, tanh)
$W_1$ & $W_2$ are learnable parameters.
$W_1 \in \mathbb{R}^{d_m \times d_f}$, $W_2 \in \mathbb{R}^{d_f \times d_m}$

output of FCL, call it $\hat{Z}_j \in \mathbb{R}^{T \times d_m}$

**Output layer**:

$\tilde{z}_j = \hat{z}_j W_p + b_p \in \mathbb{R}^v; W_p \in \mathbb{R}^{d_m \times v}$
