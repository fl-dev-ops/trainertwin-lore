---
title: "Deep Generative Models (GenAI, IITM) class notes — page 78"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 78
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**ELBO optimization to learn the Decoding parameters in a DDPM**

Recall, in a VAE,
$$ \log p_\theta(x) = \log \int_z p_\theta(x,z) dz $$

$$ J_\theta(q_\phi) = \mathbb{E}_{q_\phi(z|x)} \log \frac{p_\theta(x,z)}{q_\phi(z|x)}} \quad : \text{Evidence Lower Bound (ELBO)} $$

In a DDPM,
$$ J_\theta(q)^{DDPM} = \mathbb{E}_{q(x_1, x_2, \dots, x_T | x_0)} \log \frac{p_\theta(x_0, x_1, x_2, \dots, x_T)}{q(x_1, x_2, \dots, x_T | x_0)} $$

**Boxed:**
$$ J_\theta(q)^{DDPM} = \mathbb{E}_{q(x_{1:T}|x_0)} \log \frac{p_\theta(x_{0:T})}{q(x_{1:T}|x_0)} $$

$$ x_{1:T} = (x_1, x_2, \dots, x_T) \quad x_{0:T} = (x_0, x_1, \dots, x_T) $$
