---
title: "Deep Generative Models (GenAI, IITM) class notes — page 88"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 88
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\Rightarrow q(x_{t-1}|x_t, x_0) \propto \frac{\exp-[\|x_t - () \|_2^2] \cdot \exp-(\|x_{t-1} - () \|_2^2)}{\exp - [\|x_{t-1} - () \|_2^2]}$
$$ \propto \exp - \left[ \|x_{t-1} - \mu_q \|_2^2 \right] $$
obtained via completion of the square method

$q(x_{t-1}|x_t, x_0) = N(x_{t-1}; \mu_q(x_t, x_0), \Sigma_q)$

where
$$ \mu_q(x_t, x_0) = \frac{\sqrt{\alpha_t}.(1-\bar{\alpha}_{t-1}).x_t + \sqrt{\bar{\alpha}_{t-1}}(1-\alpha_t).x_0}{1-\bar{\alpha}_t} $$
$$ \Sigma_q = \underbrace{\frac{(1-\alpha_t)(1-\bar{\alpha}_{t-1})}{1-\bar{\alpha}_t}}_{\sigma_q^2} . I $$
$$ = \sigma_q^2 . I $$

Both $\mu_q$ & $\Sigma_q$ and $\therefore$ $q(x_{t-1}|x_t, x_0)$ are computable & known.
