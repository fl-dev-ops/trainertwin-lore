---
title: "Deep Generative Models (GenAI, IITM) class notes — page 64"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 64
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Training the Decoder**

$$
\nabla_\theta J_\theta(q_\phi) = \nabla_\theta \left[ \mathbb{E}_{q_\phi(z|x)} \log p_\theta(x|z) \right]
$$
$$
\nabla_\theta \left[ D_{KL} \left( q_\phi(z|x) || p(z) \right) \right] = 0
$$

To find $\nabla_\theta \left[ \mathbb{E}_{q_\phi(z|x)} \log p_\theta(x|z) \right]$

$\phi$ is a constant

[Diagram showing the forward pass for training the decoder: $x_i$ goes into encoder $q_\phi(z|x)$ to produce $\mu_\phi(x_i)$ and $\Sigma_\phi(x_i)$. A sample $z_j$ is drawn and fed into decoder $p_\theta(x|z)$ to produce $\hat{x}_\theta(z_j)$. The reconstruction error between $x_i$ and $\hat{x}_\theta(z_j)$, given by $\frac{1}{M}\sum ||x_i - \hat{x}_\theta(z_j)||_2^2$, is used to compute the gradient $\nabla_\theta \frac{1}{M} \sum ||x_i - \hat{x}_\theta(z_j)||_2^2$.]

$$
\epsilon_1 \dots \epsilon_M \sim \mathcal{N}(0, I)
$$
$$
z_j = \mu_\phi(x_i) + \Sigma_\phi(x_i) \cdot \epsilon_j \quad j=1 \dots M
$$

$$
\theta^{t+1} \leftarrow \theta^t + \alpha \nabla_\theta J_\theta(q_\phi)
$$

One training step for the Decoder
