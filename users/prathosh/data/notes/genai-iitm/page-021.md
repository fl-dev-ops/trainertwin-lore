---
title: "Deep Generative Models (GenAI, IITM) class notes — page 21"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 21
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**To Train the Generator Network**

Sample $z_1 \dots z_{B_2} \sim N(0, I)$

[Figure: A block diagram showing the training process for a generator network. An input `z` (specifically `z_1 ... z_{B_2}`) is fed into the generator block `G_\theta(z)`. The output `g_\theta(z_1) ... g_\theta(z_{B_2}) \sim P_\theta` is then fed into the discriminator block `D_\omega()`. The discriminator's weights `w` are marked as "fixed w". The output of the discriminator is used to compute the loss `\frac{1}{B_2} \sum_{j=1}^{B_2} \log(1 - D_\omega(G_\theta(z_j)))`. The gradient of this loss, `\nabla_\theta J_{GAN}(\theta, \omega)`, is then computed. A red arrow shows this gradient being used to "update \theta" of the generator. A note says "update \theta only with w a constant".]

$$
J_{GAN} = \left[ \frac{1}{B_2} \sum_{j=1}^{B_2} \log(1 - D_\omega(G_\theta(z_j))) \right]
$$

$$
\theta^{t+1} \leftarrow \theta^t - \alpha_2 \nabla_\theta J_{GAN}(\theta, \omega)
$$
$\qquad \qquad \hookrightarrow min.$

---
Training VDM or GAN
---
