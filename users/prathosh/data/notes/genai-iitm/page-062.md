---
title: "Deep Generative Models (GenAI, IITM) class notes — page 62"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 62
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

- Decoder, with fixed parameters $\theta$
- Reparam, Ild of $\phi$
- Encoder,

**Boxed:** Thus, we obtain the $\nabla_\phi \mathbb{E}_{q_\phi(z|x)} \log p_\theta(x|z)$

To compute $\nabla_\phi D_{KL} \left[ q_\phi(z|x) \Vert p_\theta(z) \right]$

$p_\theta(z)$ : Latent prior, typically assumed to be $N(0, I)$

$q_\phi(z|x) = N(z; \mu_\phi(x), \Sigma_\phi(x))$ : Encoder's output

$\therefore D_{KL} \left[ q_\phi(z|x) \Vert p_\theta(z) \right]$
$$ = D_{KL} \left[ N(\mu_\phi(x), \Sigma_\phi(x)) \Big\Vert N(0, I) \right] $$
$$ = -\frac{1}{2} \log |\Sigma_\phi(x)| - K + tr[\Sigma_\phi(x)] + ||\mu_\phi(x)||_2^2 : \text{Can be estimated} $$
