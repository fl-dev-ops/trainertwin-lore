---
title: "Deep Generative Models (GenAI, IITM) class notes — page 92"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 92
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

positional Embedding :
$p: t \to \hat{t}, \quad t \in \mathbb{Z}^+, \hat{t} \in \mathbb{R}^d$
$$
\hat{t}(t)_i = \begin{cases} \sin(\omega_k t) & \text{if } i=2k \\ \cos(\omega_k t) & \text{if } i=2k+1 \end{cases}
$$
$$
\omega_k = \frac{1}{(10000)^{2k/d}}
$$

---

**ELBO Equivalence** :
Recall, $\frac{1}{2\sigma_q^2} || \mu_\theta(x_t) - \mu_q(x_t, x_0) ||_2^2$

$$
\mu_q(x_t, x_0) = \frac{(1-\bar{\alpha}_{t-1}).\sqrt{\alpha_t}}{1-\bar{\alpha}_t} x_t + \frac{(1-\alpha_t).\sqrt{\bar{\alpha}_{t-1}}}{1-\bar{\alpha}_t} \cdot x_0
$$
$$
\mu_\theta(x_t) = \frac{(1-\bar{\alpha}_{t-1}).\sqrt{\alpha_t}}{1-\bar{\alpha}_t} x_t + \frac{(1-\alpha_t).\sqrt{\bar{\alpha}_{t-1}}}{1-\bar{\alpha}_t} \hat{x}_\theta(x_t)
$$
where $\hat{x}_\theta(x_t)$ is the output of a Neural Network.

with this, $\frac{1}{2\sigma_q^2} || \mu_\theta - \mu_q ||_2^2$
