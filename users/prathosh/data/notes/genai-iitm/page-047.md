---
title: "Deep Generative Models (GenAI, IITM) class notes — page 47"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 47
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ = \log \int_z q(z|x) \left[ \frac{p_\theta(x,z)}{q(z|x)} \right] dz $$
$$ \therefore \int_z q(z|x) g(z) dz $$
$$ = \mathbb{E}_{q(z|x)} g(z) $$
$$ L(\theta) = \log \mathbb{E}_{q(z|x)} \left( \frac{p_\theta(x,z)}{q(z|x)} \right) $$

**Jensen's Inequality**
$$ \log \mathbb{E}(\,) \ge \mathbb{E} \log (\,) $$

$$ L(\theta) = \log \mathbb{E}_{q(z|x)} \left( \frac{p_\theta(x,z)}{q(z|x)} \right) $$
$$ \ge \mathbb{E}_{q(z|x)} \log \left( \frac{p_\theta(x,z)}{q(z|x)} \right) \quad \therefore \text{denote with } J_\theta(q) $$

$$ L(\theta) \ge J_\theta(q) \text{, called the Evidence Lower Bound (ELBO)} $$
[An arrow points from $L(\theta)$ to the word "Evidence"]

$J_\theta(q)$ is a function of both the model parameters $\theta$ & the density on $z$, $q(z|x)$
$q(z|x)$: variational Latent posterior

$$ \theta^* = \underset{\theta}{\text{argmax}} \ L(\theta) \quad \therefore \text{original max likelihood problem} $$
