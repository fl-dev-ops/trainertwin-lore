---
title: "Deep Generative Models (GenAI, IITM) class notes — page 65"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 65
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**VAE**

Recap on training of a VAE

Given $D = \{x_i\}_{i=1}^n \sim iid P_x$, $x \in \mathbb{R}^d, z \in \mathbb{R}^k$
$k \ll d$.

[Figure: A block diagram of a Variational Autoencoder. An input `x` of `d-dim` goes into an encoder block `q_phi(z|x)` labeled `Enc`. The encoder outputs `mu_phi(x)` of size `K` and a vector `[sigma_1, sigma_2, ..., sigma_k]^T` of size `K`. These are used to sample `z_j` of `k-dim`, which is then fed into a decoder block `p_theta(x|z)` labeled `Dec`. The decoder outputs `x_hat_theta(z)` of `d-dim`.]

$\Sigma_\phi(x) = diag([\sigma_1 ... \sigma_k])$

$\epsilon_1, ..., \epsilon_M \sim N(0, I)$

$z_j = \mu_\phi(x) + [\sigma_1 ... \sigma_k]^T \cdot I \odot \epsilon_j$ Reparam.

Typically, $q_\phi(z|x) \sim N(z; \mu_\phi(x), \Sigma_\phi(x))$

$\Sigma_\phi(x) = diag(\sigma_1, \sigma_2, ..., \sigma_k)$

$J_\theta(q_\phi) = \mathbb{E}_{q_\phi(z|x)} \log P_\theta(x|z) - D_{KL}[q_\phi(z|x) || P(z)]$

$= \sum \|x - \hat{x}_\phi(z)\|_2^2 - (\frac{1}{2} \log |\Sigma_\phi(x)| - K + tr(\Sigma_\phi(x)) + \|\mu_\phi(x)\|_2^2)$

$\theta$ & $\phi$ are updated alternatively via gradient descent.
