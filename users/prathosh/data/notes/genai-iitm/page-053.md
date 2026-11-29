---
title: "Deep Generative Models (GenAI, IITM) class notes — page 53"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 53
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Algorithm for Neural Lat. var. Model**

$$P_\theta(x) = \int_z P_\theta(x,z) dz$$

$$\theta^*, q^* = \underset{\theta, q}{\text{argmax}} \ J_\theta(q)$$

Consider $$J_\theta(q) = \mathbb{E}_{q(z|x)} \log \frac{P_\theta(x,z)}{q(z|x)}$$

$$= \mathbb{E}_{q(z|x)} \log \frac{P_\theta(x|z) \cdot P_\theta(z)}{q(z|x)}$$

$$= \mathbb{E}_{q(z|x)} \log P_\theta(x|z) - \mathbb{E}_{q(z|x)} \log \frac{q(z|x)}{P_\theta(z)}$$

**Boxed:** $$J_\theta(q) = \mathbb{E}_{q(z|x)} \log P_\theta(x|z) - D_{KL}\left(q(z|x) \ || \ P_\theta(z)\right)$$

**To optimize $J_\theta(q)$ using Neural Networks**

Represent $P_\theta(x|z)$ & $q(z|x)$ via Neural Networks.
$P_\theta(x|z)$: conditional data likelihood
$q(z|x)$: variational Latent posterior density
