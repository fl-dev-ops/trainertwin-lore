---
title: "Deep Generative Models (GenAI, IITM) class notes — page 99"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 99
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

b) DDPM as score-predictors.

suppose $t \sim N(t; \mu_t, \Sigma_t) = p(t)$

Tweedie's formula:
$$ \mathbb{E}[\mu_t|t] = t + \Sigma_t \cdot \nabla_t \log p(t) $$
where $\nabla_t \log p(t)$ defined as the "score function".

Recall, that in a DDPM,
$$ q(x_t|x_0) = N(x_t; \sqrt{\bar{\alpha}_t} \cdot x_0, (1-\bar{\alpha}_t)I) $$

Apply Tweedie's formula to above,
$$ \mathbb{E}(\mu|x_t) = x_t + (1-\bar{\alpha}_t) \cdot \nabla_{x_t} \log p(x_t) $$
The best estimate for $\mathbb{E}(\mu|x_t)$ is the true mean. $\Rightarrow \mathbb{E}(\mu|x_t) = \sqrt{\bar{\alpha}_t} \cdot x_0$.

$$ \sqrt{\bar{\alpha}_t} \cdot x_0 = x_t + (1-\bar{\alpha}_t) \cdot \nabla_{x_t} \log p(x_t) $$

Rearranging the terms,

**Boxed:**
$$ x_0 = \frac{x_t + (1-\bar{\alpha}_t) \cdot \nabla_{x_t} \log p(x_t)}{\sqrt{\bar{\alpha}_t}} $$
