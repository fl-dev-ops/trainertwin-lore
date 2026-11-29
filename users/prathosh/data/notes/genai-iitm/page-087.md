---
title: "Deep Generative Models (GenAI, IITM) class notes — page 87"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 87
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
x_t = \sqrt{\alpha_t \cdot \alpha_{t-1} \dots \alpha_1} \cdot x_0 + \sqrt{1 - \alpha_t \alpha_{t-1} \dots \alpha_1} \cdot \epsilon
$$
$\epsilon \sim N(0, I)$

**Boxed:** $x_t = \sqrt{\bar{\alpha}_t} \cdot x_0 + \sqrt{1 - \bar{\alpha}_t} \cdot \epsilon$

where $\bar{\alpha}_t = \prod_{i=1}^t \alpha_i$, $\epsilon \sim N(0, I)$

$$
q(x_t | x_0) = \mathcal{N}(x_t; \sqrt{\bar{\alpha}_t} \cdot x_0, (1-\bar{\alpha}_t)I)
$$

$\Rightarrow$ $t^{th}$ latent can be obtained directly from the data ($x_0$), without hopping for t-steps.

Getting back to the consistency term
$$
q(x_{t-1} | x_t, x_0) = \frac{q(x_t | x_{t-1}) \cdot q(x_{t-1} | x_0)}{q(x_t | x_0)}
$$

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{\alpha_t} x_{t-1}, (1-\alpha_t)I)
$$

$$
q(x_t | x_0) = \mathcal{N}(x_t; \sqrt{\bar{\alpha}_t} x_0, (1-\bar{\alpha}_t)I)
$$

$$
q(x_{t-1} | x_0) = \mathcal{N}(x_{t-1}; \sqrt{\bar{\alpha}_{t-1}} x_0, (1-\bar{\alpha}_{t-1})I)
$$
