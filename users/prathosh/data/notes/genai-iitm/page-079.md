---
title: "Deep Generative Models (GenAI, IITM) class notes — page 79"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 79
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Optimizing the ELBO for DDPM**

$J_{\theta}(q)^{DDPM} = \mathbb{E}_{q(x_{1:T}|x_0)} \log \frac{P_{\theta}(x_{0:T})}{q(x_{1:T}|x_0)}$

We have,
$$p_{\theta}(x_{0:T}) = p(x_T) \prod_{t=1}^{T} p_{\theta}(x_{t-1}|x_t)$$
$$p(x_T) = N(0, I)$$

Similarly, $q(x_{1:T}|x_0) = \prod_{t=1}^{T} q(x_t|x_{t-1})$ :

$q(x_{1:T}|x_0) = q(x_1|x_0) \cdot q(x_2|x_1, x_0) q(x_3|x_2, x_1, x_0)$
$q(z|x) \qquad \dots q(x_T|x_{T-1}, x_{T-2}, \dots x_0)$
$$= \prod_{t=1}^{T} q(x_t|x_{t-1})$$
the forward | Encoding
is first order Markov
