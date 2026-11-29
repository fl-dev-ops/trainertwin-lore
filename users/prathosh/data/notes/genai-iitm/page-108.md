---
title: "Deep Generative Models (GenAI, IITM) class notes — page 108"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 108
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

The above forward process is not Markovian.

$\Rightarrow x_t \not\perp x_0 | x_{t-1}$.

**Boxed:**
In the above process,
$$q_{\sigma}(x_t|x_0) = \mathcal{N}(x_t; \sqrt{\alpha_t}.x_0, \sqrt{1-\alpha_t}.I)$$
the same as DDPM.

since, $q_{\sigma}(x_t|x_0)$, conditional of $x_t$ given $x_0$ is the same in both DDPM & DDIM, the ELBO for both of them are the same & optimizing the ELBO leads to the same solution.

$\therefore$ the ELBO in DDPM | DDIM depends only on $q(x_t|x_0)$

$\Rightarrow$ as long as $q(x_t|x_0)$ is same as that of DDPMs, any process can be used. & leads to the same solution for ELBO.

as far as $q(x_t|x_0)$ is same as DDPM, any definition for $q(x_{1:T}|x_0)$ can be chosen.
