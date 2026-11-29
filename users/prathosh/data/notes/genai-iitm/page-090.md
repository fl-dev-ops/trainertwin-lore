---
title: "Deep Generative Models (GenAI, IITM) class notes — page 90"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 90
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

ELBO for DDPM:

**Boxed:**
$$
J_\theta(q) = \underset{q(x_1|x_0)}{\mathbb{E}} \log P_\theta(x_0|x_1) - \sum_{t=2}^{T} \underset{q(x_t|x_0)}{\mathbb{E}} \frac{1}{2\sigma_q^2} || \mu_\theta - \mu_q ||_2^2
$$
where $x_T \sim N(0, I)$

---

**To compute the reconstruction term :**

Consider $\log P_\theta(x_0|x_1)$

We know, $P_\theta(x_{t-1}|x_t) = N(x_{t-1}; \mu_\theta(x_t), \Sigma_q)$

$\Rightarrow P_\theta(x_0|x_1) = N(x_0; \mu_\theta(x_1), \sigma_q^2 I)$

$$
\log P_\theta(x_0|x_1) = \log \frac{\exp - \{ \frac{||x_0 - \mu_\theta(x_1)||_2^2}{2\sigma_q^2} \}}{(2\pi\sigma_q^2)^{d/2}}
$$

$$
= -\frac{||x_0 - \mu_\theta(x_1)||_2^2}{2\sigma_q^2} - (\frac{d}{2} \log 2\pi\sigma_q^2)
$$
Ind of $\theta$

$\Rightarrow \log P_\theta(x_0|x_1) \propto -\frac{||x_0 - \mu_\theta(x_1)||}{2\sigma_q^2}$
