---
title: "Deep Generative Models (GenAI, IITM) class notes — page 101"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 101
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

To compute the true score
---
$$x_0 = \frac{x_t + (1-\alpha_t). \nabla_{x_t} \log p(x_t)}{\sqrt{\alpha_t}} \quad -(1)$$

Also, $$x_0 = \frac{x_t - \sqrt{1-\bar{\alpha}_t} \cdot \epsilon_t}{\sqrt{\bar{\alpha}_t}} \quad \text{by definition} \quad \epsilon_t \sim N(0, I)$$
$$-(2)$$

Equating (1) & (2), & rearranging
$$\nabla_{x_t} \log p(x_t) = -\frac{1}{\sqrt{1-\bar{\alpha}_t}} \epsilon_t.$$

True score = negatively scaled noise

$\Rightarrow$ a DDPM trained to regress over added noise, is implicitely predicting the score function.

---

**Guided Diffusion Models for Conditional Generation.**

Data: $(x_0, y)$ where $y$: conditioning variable

Eg: $x_0$: Image $y$: Class-label
$y$: text embedding
