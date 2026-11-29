---
title: "Deep Generative Models (GenAI, IITM) class notes — page 93"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 93
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \frac{1}{2\sigma_q^2} \left\| \frac{1-\alpha_t \sqrt{\bar{\alpha}_{t-1}}}{1-\bar{\alpha}_t} \left( \hat{x}_\theta(x_t) - x_0 \right) \right\|_2^2$

$= \frac{1}{2\sigma_q^2} \frac{(1-\alpha_t)^2 \bar{\alpha}_{t-1}}{(1-\bar{\alpha}_t)^2} \left\| \hat{x}_\theta(x_t) - x_0 \right\|_2^2$

[Diagram: A U-net block takes input $x_t, t$ and outputs $\hat{x}_\theta(x_t)$. The block shows a decrease in dimension followed by an increase, with parameters $\theta$. An arrow points from the block, labeled "Regressor on the input data point $x_0$". The expression $\| \hat{x}_\theta(x_t) - x_0 \|_2^2$ is written to the right.]

The above network can be viewed as a "denoiser" for the datapoint $x_0$, at all noisy instances $x_t$.

unlike in a GAN/VAE, the Neural Network that gets trained in a DDPM, does not output the novel data point from $P_{x_0}$ (true data dist).
