---
title: "Deep Generative Models (GenAI, IITM) class notes — page 19"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 19
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$w^{t+1} \leftarrow w^t + \alpha_1 \nabla_w J_{GAN}(\theta, w)$: one grad. descent step through Discriminator
$\qquad \qquad \downarrow$
$\qquad \quad$ step-size

$\theta$ is kept a constant

$$
\theta^* = \underset{\theta}{\operatorname{argmin}} J_{GAN}(\theta, w)
$$
$$
\approx \underset{\theta}{\operatorname{argmin}} \left[ \frac{1}{B_1} \sum_{i=1}^{B_1} \log D_w(x_i) + \frac{1}{B_2} \sum_{j=1}^{B_2} \log(1-D_w(\hat{x}_j)) \right]
$$
[The first term is crossed out] Independent of $\theta$
$$
\approx \underset{\theta}{\operatorname{argmin}} \left[ \frac{1}{B_2} \sum_{j=1}^{B_2} \log 1-D_w(G_\theta(z_j)) \right]
$$

$\theta^{t+1} \leftarrow \theta^t - \alpha_2 \nabla J_{GAN}(\theta, w)$: one grad. descent step through the generator
$\qquad \qquad \hookrightarrow$ step size.

$w$ is kept a constant.
