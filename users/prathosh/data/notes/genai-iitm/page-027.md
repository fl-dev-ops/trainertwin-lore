---
title: "Deep Generative Models (GenAI, IITM) class notes — page 27"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 27
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Figure: A diagram of a conditional generator G_theta taking a latent vector z and a label y as input, and outputting a generated sample x_hat.]
$z \sim N(0, I)$
$y$
$\hookrightarrow$ one-hot Encoding
$[0, 0, ..., 1, 0, 0, 0]$
$G_\theta(z) \longrightarrow \hat{x}|y \sim P_{\hat{x}|y}^{\theta}$

[Figure: A diagram of a conditional discriminator D_omega taking a sample (x or x_hat) and a label y as input, and outputting 0 or 1.]
$x \text{ or } \hat{x}$
$y$
$D_\omega() \longrightarrow 0/1$

$J(\theta, \omega) = \underset{x, y \sim P_{x|y}}{\mathbb{E}} \log D_\omega(x, y) +$
$\underset{\hat{x}, y \sim P_{\hat{x}|y}^{\theta}}{\mathbb{E}} \log 1 - D_\omega(\hat{x}, y)$

---

**Inference with GANs/VDM**

**Input**: A trained generator network $G_{\theta^*}$

**Output**: A sample from $P_x$ which is not present in $D$.

[Figure: A diagram of a trained generator G_theta* taking a latent vector z_best and a label y as input, and outputting a sample x_best.]
$z_{best} \longrightarrow G_{\theta^*}(z) \longrightarrow x_{best}$
$y \longrightarrow$
$z_{best} \sim N(0, I)$
$x_{best}$ corresponding to the class-label specified by $y$.
