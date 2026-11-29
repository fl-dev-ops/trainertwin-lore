---
title: "Deep Generative Models (GenAI, IITM) class notes — page 70"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 70
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Vector quantized VAE (VQ-VAE)**

In VQ-VAE, the latent space is discrete & vector-quantized using a learnable dictionary.

$\{z_1, z_2, \dots, z_M\}$ : lat. Dictionary

[Diagram: A block diagram of a VQ-VAE. An input $x_i$ goes into an encoder $q_{\phi}$, which outputs $\hat{z}_e(x_i)$. This is quantized to $\hat{z}_q(x_i)$ and fed into a decoder $p_{\theta}$, which outputs $\hat{x}_i$.]

$z_i \in \mathbb{R}^K$, $\hat{z}_e(x_i) \in \mathbb{R}^{K \times P}$ : p-vectors from the lat. dict

Suppose there are M latent vectors of K-dim each in the dictionary.

$$L = \{z_1, z_2, \dots, z_M\}, \quad z_i \in \mathbb{R}^K$$

$$z_q(x_i) = z_{j^*}, \quad j^* = \underset{j=1 \dots M}{\operatorname{argmin}} ||z_e(x_i) - z_j||_2^2$$

$z_e(x_i)$ : column of $\hat{z}_e(x_i)$ $\rightarrow$ vector quantization

In practice, the latent space is designed to be a tensor of latent dictionary.
