---
title: "Deep Generative Models (GenAI, IITM) class notes — page 89"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 89
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
D_{KL} \left( q(x_{t-1}|x_t, x_0) \middle\| p_\theta(x_{t-1}|x_t) \right)
$$
$$
p_\theta(x_{t-1}|x_t) = \mathcal{N}(x_{t-1}; \mu_\theta, \tilde{\Sigma}_q)
$$
$$
\Rightarrow D_{KL} \left( q(x_{t-1}|x_t, x_0) \middle\| p_\theta(x_{t-1}|x_t) \right)
$$
$$
= D_{KL} \left[ \mathcal{N}(x_{t-1}; \mu_q, \Sigma_q) \middle\| \mathcal{N}(x_{t-1}; \mu_\theta, \tilde{\Sigma}_q) \right]
$$
$$
= \frac{1}{2} \left[ \log \frac{|\tilde{\Sigma}_q|}{|\Sigma_q|} - d + tr(\tilde{\Sigma}_q^{-1} \Sigma_q) + (\mu_\theta - \mu_q)^T \tilde{\Sigma}_q^{-1} (\mu_\theta - \mu_q) \right]
$$
[In the formula above, the term $\log \frac{|\tilde{\Sigma}_q|}{|\Sigma_q|}$ is crossed out. The term $d$ is crossed out. The term $\tilde{\Sigma}_q^{-1} \Sigma_q$ inside $tr(\cdot)$ is crossed out and replaced with $I$ below it. Below the term $\tilde{\Sigma}_q^{-1}$, it is written "$(\sigma_q^2 I)^{-1}$".]
$$
= \frac{1}{2\sigma_q^2} ||\mu_\theta - \mu_q||_2^2 \quad : \text{Regression over } \mu_q
$$
