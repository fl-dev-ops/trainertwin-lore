---
title: "Deep Generative Models (GenAI, IITM) class notes — page 118"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 118
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Given X, compute the query, key & the value Matrices.

$Q = XW^q$ , $W^q \in \mathbb{R}^{d_m \times d_k}$

$K = XW^k$ $W^k \in \mathbb{R}^{d_m \times d_k}$

$V = XW^v$ $W^v \in \mathbb{R}^{d_m \times d_v}$

$W^q, W^v \& W^k$ are learnable parameters.

$q, K \in \mathbb{R}^{T \times d_k}$ , $V \in \mathbb{R}^{T \times d_v}$

**Computing the Attention weights**

$$
A = \text{softmax}\left(\frac{qK^T}{\sqrt{d_k}}\right), A \in \mathbb{R}^{T \times T}
$$

$$
\text{Attention}(Q, K, V) = AV = Z \in \mathbb{R}^{T \times d_v}
$$

$$
\text{Attention}( \ ) : X^{T \times d_m} \longrightarrow Z^{T \times d_v}
$$
