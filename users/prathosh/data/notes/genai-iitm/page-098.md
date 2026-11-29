---
title: "Deep Generative Models (GenAI, IITM) class notes — page 98"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 98
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\mu_q (x_t, x_o) = \frac{\sqrt{\alpha_t}.(1-\bar{\alpha}_{t-1}).x_t + \sqrt{\bar{\alpha}_{t-1}}.(1-\alpha_t) \left( \frac{x_t - \sqrt{1-\bar{\alpha}_t} \epsilon_t}{\sqrt{\bar{\alpha}_t}} \right)}{1-\bar{\alpha}_t} \quad x_o
$$

$$
\mu_q (x_t, \epsilon_t) = \frac{1}{\sqrt{\alpha_t}} \cdot x_t - \frac{1-\alpha_t}{\sqrt{1-\bar{\alpha}_t} \cdot \sqrt{\alpha_t}} \cdot \epsilon_t
$$

$$
\mu_\theta (x_t) = \frac{1}{\sqrt{\alpha}} \cdot x_t - \frac{1-\alpha_t}{\sqrt{1-\bar{\alpha}_t} \cdot \sqrt{\alpha_t}} \cdot \hat{\epsilon}_\theta(x_t)
$$

Consistency term $= \frac{1}{2\sigma_q^2} || \mu_q - \mu_\theta ||_2^2$

$$
= \frac{1}{2\sigma_q^2} \frac{(1-\alpha_t)^2}{(1-\bar{\alpha}_t)\alpha_t} \left[ || \epsilon_t - \hat{\epsilon}_\theta(x_t) ||_2^2 \right]
$$

$$
\propto || \epsilon_t - \hat{\epsilon}_\theta(x_t) ||_2^2
$$

Regression over the added noise

[Figure: A diagram of a U-net model acting as a regressor on added noise.]
The diagram shows an input $x_t, t$ entering a U-net block parameterized by $\theta$. The U-net first decreases dimensionality and then increases it. The output of the U-net is $\hat{\epsilon}_\theta(x_t)$. This output is used to compute the loss $||\epsilon_t - \hat{\epsilon}_\theta(x_t)||_2^2$. The U-net block is labeled as a "Regressor on the added noise".
