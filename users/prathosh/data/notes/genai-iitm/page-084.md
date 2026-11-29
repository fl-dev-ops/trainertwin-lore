---
title: "Deep Generative Models (GenAI, IITM) class notes — page 84"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 84
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\mathbb{E}_{q(x_1|x_0)} \log p_\theta(x_0|x_1) + \mathbb{E}_{q(x_T|x_0)} \log \frac{p(x_T)}{q(x_T|x_0)} \\
+ \sum_{t=2}^T \mathbb{E}_{q(x_t|x_0)} \cdot \mathbb{E}_{q(x_{t-1}|x_t, x_0)} \left( \log \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)} \right)
$$

**Boxed:**
$$
= \mathbb{E}_{q(x_1|x_0)} \log p_\theta(x_0|x_1) - D_{KL}\left(q(x_T|x_0) || p(x_T)\right) \\
- \sum_{t=2}^T \mathbb{E}_{q(x_t|x_0)} \left[ D_{KL} \left( q(x_{t-1}|x_t, x_0) || p_\theta(x_{t-1}|x_t) \right) \right]
$$

The above objective of DDPM contain three terms

i) $\mathbb{E}_{q(x_1|x_0)} \log p_\theta(x_0|x_1)$ : Reconstruction term.

ii) $D_{KL}\left(q(x_T|x_0) || p(x_T)\right)$ : prior matching term
Independent of $\theta$

iii) $\sum_{t=2}^T \mathbb{E}_{q(x_t|x_0)} \left[ D_{KL} \left( \underbrace{q(x_{t-1}|x_t, x_0)}_{\text{"Known" denoising}} || \underbrace{p_\theta(x_{t-1}|x_t)}_{\text{learnable denoising}} \right) \right]$
