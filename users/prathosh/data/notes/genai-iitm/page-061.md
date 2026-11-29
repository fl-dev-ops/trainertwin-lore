---
title: "Deep Generative Models (GenAI, IITM) class notes — page 61"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 61
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Figure: A computational graph showing the forward and backward pass for a variational autoencoder, illustrating the reparameterization trick and gradient flow.]

**Forward pass:**
i) Given an $x_i \in D$, pass it through the Encoder, to obtain $\mu_\phi(x_i)$ & $\Sigma_\phi(x_i)$

ii) sample $\epsilon_1 \dots \epsilon_M \sim N(0,I)$ outside the NNs.

iii) compute $z_1 \dots z_M$ via reparameterization.

iv) pass all of $z_1 \dots z_M$ through the Decoder to compute $\hat{x}_\theta(z_j)$

v) Compute $-\frac{1}{M} \sum_{j=1}^M \|x_i - \hat{x}_\theta(z_j)\|_2^2$

**Backward pass:**
i) compute the grad. $\nabla_\phi \left( -\frac{1}{M} \sum_{j=1}^M \|x_i - \hat{x}_\theta(z_j)\|_2^2 \right)$

ii) Back prop through
