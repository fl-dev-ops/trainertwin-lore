---
title: "Deep Generative Models (GenAI, IITM) class notes — page 95"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 95
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Inference or Sampling in a DDPM**

To get a sample $x_0 \sim p_{x_0}$, we need to traverse through the backward / Decoding process: $x_T \rightarrow x_{T-1} \rightarrow x_{T-2} \cdots \rightarrow x_0$

$\Rightarrow$ we need to sample iteratively from decoding distributions:

$x_{t-1} \sim p_\theta(x_{t-1}|x_t)$ for $t=T$ to 1

$x_T \sim N(0, I)$, $x_{T-1} \sim p_\theta(x_{T-1}|x_T)$
$x_{T-2} \sim p_\theta(x_{T-2}|x_{T-1})$
.
.
.
$x_0 \sim p_\theta(x_0|x_1)$

We have,
$x_{t-1} \sim p_\theta(x_{t-1}|x_t)$
$$p_\theta(x_{t-1}|x_t) = N(x_{t-1}; \mu_\theta^*(x_t), \sigma_q^2 \cdot I)$$
$$x_{t-1} = \mu_\theta^*(x_t) + \sigma_q \cdot \epsilon \quad \epsilon \sim N(0, I)$$

Where $\mu_\theta^*(x_t) = \frac{(1-\bar{\alpha}_{t-1}).\sqrt{\alpha_t}}{1-\bar{\alpha}_t} x_t + \frac{(1-\alpha_t).\sqrt{\bar{\alpha}_{t-1}}}{1-\bar{\alpha}_t} \cdot \hat{x}_\theta(x_t)$
