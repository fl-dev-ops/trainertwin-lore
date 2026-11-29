---
title: "Deep Generative Models (GenAI, IITM) class notes — page 59"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 59
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$x_i \in \mathbb{R}^d, z_i \in \mathbb{R}^k, \mu_\phi(x_i) \in \mathbb{R}^k, \Sigma_\phi(x_i) \in \mathbb{R}^{k \times k}$.

[Figure: A diagram of a Variational Autoencoder, showing an encoder $q_\phi(z|x)$ taking $x_i$ to produce parameters $\mu_\phi(x_i)$ and $\Sigma_\phi(x_i)$, which are used to sample $z_i$. The sample $z_i$ is then passed to a decoder $P_\theta(x|z)$ which outputs parameters for the reconstruction $\hat{x}_\theta(z_i)$.]

$\epsilon_i \sim N(0, I), z_i = \mu_\phi(x_i) + \Sigma_\phi(x_i) . \epsilon_i$ <- accomplished using reparam.

**Boxed:** wanted -> $z_i \sim q_\phi(z|x) = N(z; \mu_\phi(x_i), \Sigma_\phi(x_i))$

$$ \nabla_\phi \mathbb{E}_{q_\phi(z|x)} \log P_\theta(x|z) = \nabla_\phi \underset{P_\epsilon}{\mathbb{E}} \log P_\theta(x|g(\epsilon)) $$
$$ = \nabla_\phi \left( \frac{1}{M} \sum_{j=1}^M \log P_\theta(x|g(\epsilon_j)) \right) \quad \text{L.L.N} $$
$\epsilon_1, \epsilon_2, ..., \epsilon_M \sim P_\epsilon$

**To compute $\log P_\theta(x|g(\epsilon_j))$:**

parameterize $P_\theta(x|z)$ via some known distribution & use the Decoder to output its parameters.

Eg: $P_\theta(x|z) = N(x; \hat{x}_\theta(z), I)$
