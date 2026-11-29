---
title: "Deep Generative Models (GenAI, IITM) class notes — page 120"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 120
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Multi-Head Attention**

Define $h \in \mathbb{R}^+$, as the number of attention heads.

Typically, $d_k = d_m / h$.

for each of 'h-heads',
$$ q_j = X W_j^q \in \mathbb{R}^{T \times d_k} $$
$$ K_j = X W_j^k \in \mathbb{R}^{T \times d_k} $$
$$ V_j = X W_j^v \in \mathbb{R}^{T \times d_v} $$

$$ Z_j = \text{Attention}(q_j, K_j, V_j) \in \mathbb{R}^{T \times d_v} $$

All the individual heads are concatenated,
$$ Z_c = \left[ Z_1; Z_2; Z_3 \dots; Z_h \right] \in \mathbb{R}^{T \times (d_v . h)} $$
$$ = \mathbb{R}^{T \times d_m} $$

Multi-head Attention$(X) = Z_c \cdot W^c \in \mathbb{R}^{T \times d_m}$

$$ W^c \in \mathbb{R}^{(d_v . h) \times d_m} $$
$$ X \in \mathbb{R}^{T \times d_m} \longrightarrow Z \in \mathbb{R}^{T \times d_m} $$
