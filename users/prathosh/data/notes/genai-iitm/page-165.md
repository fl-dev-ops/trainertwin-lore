---
title: "Deep Generative Models (GenAI, IITM) class notes — page 165"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 165
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Flow Matching with Gaussian Flow Fields.

$P_t(x|z) = N(x; \alpha_t z, \beta_t^2 I)$

$\epsilon \sim N(0, I)$

$x_t = \alpha_t z + \beta_t \epsilon \text{ , } \Rightarrow x_t \sim P_t(x|z)$

For the above path,

$u_t^{tar}(x|z) = \left(\dot{\alpha}_t - \frac{\dot{\beta}_t}{\beta_t} \cdot \alpha_t\right) z + \frac{\dot{\beta}_t}{\beta_t} x$

$L_{CFM}(\theta) = \mathbb{E}_{t \sim U, z \sim P_{data}, x \sim N(\alpha_t z, \beta_t^2 I)} \left( \quad \right)$

$\left( \left\| u_t^\theta(x) - \left(\dot{\alpha}_t - \frac{\dot{\beta}_t}{\beta_t} \alpha_t\right) z - \frac{\dot{\beta}_t}{\beta_t} x \right\|_2^2 \right)$

$= \left\| u_t^\theta(\alpha_t z + \beta_t \epsilon) - (\dot{\alpha}_t z + \dot{\beta}_t \epsilon) \right\|_2^2$
