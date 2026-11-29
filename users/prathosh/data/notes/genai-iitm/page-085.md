---
title: "Deep Generative Models (GenAI, IITM) class notes — page 85"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 85
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consistency or denoising matching term.

**Objective** : $\theta^* = \underset{\theta}{\operatorname{argmax}} \ J_{\theta}(q) \ (\text{ELBO})$

**Estimating the DKL in the Consistency term**
$$D_{KL} \left( q(x_{t-1}|x_t, x_0) \middle\| p_{\theta}(x_{t-1}|x_t) \right)$$

**To compute $q(x_{t-1}|x_t, x_0)$**
$$q(x_{t-1}|x_t, x_0) = \frac{q(x_t|x_{t-1}, x_0) \cdot q(x_{t-1}|x_0)}{q(x_t|x_0)} \quad \text{Baye's rule}$$
$$= \frac{q(x_t|x_{t-1}) \cdot q(x_{t-1}|x_0)}{q(x_t|x_0)}$$

We know
$$q(x_t|x_{t-1}) = \mathcal{N}(x_t; \sqrt{\alpha_t} \cdot x_{t-1}, (1-\alpha_t)I)$$
$$x_t = \sqrt{\alpha_t} \cdot x_{t-1} + \sqrt{1-\alpha_t} \ \epsilon_t, \quad \epsilon_t \sim \mathcal{N}(0,I)$$
