---
title: "Deep Generative Models (GenAI, IITM) class notes — page 46"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 46
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \underset{\theta}{\operatorname{argmin}} \left[ - \int_x p(x) \log p_\theta(x) dx \right]$

**Boxed:** $\theta^* = \underset{\theta}{\operatorname{argmax}} \left[ \mathbb{E}_{p_x} \log p_\theta(x) \right]$ $\therefore$ maximum Likelihood Estimation

$\log p_\theta(x)$ : Log Likelihood function of $p_\theta(x)$

$p_\theta(x)$ in a latent variable model,
$$p_\theta(x) = \int_z p_\theta(x,z) dz$$

$\theta^* = \underset{\theta}{\operatorname{argmax}} \left[ \mathbb{E}_{p_x} \log p_\theta(x) \right]$

Let us denote $\log p_\theta(x)$ with $L(\theta)$.

Consider $L(\theta) = \log p_\theta(x)$
$$= \log \int_z p_\theta(x,z) dz$$

Suppose $q(z|x)$ denote a density function over the -
- latent variable, $z$. given $x$.

$$l(\theta) = \log \int_z p_\theta(x,z) \frac{q(z|x)}{q(z|x)} dz$$
