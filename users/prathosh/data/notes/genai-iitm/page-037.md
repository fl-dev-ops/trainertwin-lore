---
title: "Deep Generative Models (GenAI, IITM) class notes — page 37"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 37
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\hat{z} = E_{\phi}(x) \sim P_{\phi}(z), \hat{x} = g_{\theta}(z) \sim P_{\theta}(\hat{x})$
$z \sim P_z = \mathcal{N}(0, I)$

$L_{BiGAN}(\theta, w, \phi) =$
$$ \min_{\theta, \phi} \max_w \mathbb{E}_{x \sim P_x} \left[ \mathbb{E}_{\hat{z} \sim P_{\phi}} \log D_w(x, \underbrace{E_{\phi}(x)}_{\hat{z}}) \right] + $$
$$ \mathbb{E}_{z \sim P_z} \left[ \mathbb{E}_{\hat{x} \sim P_{\theta}} \log \{ 1 - D_w(\underbrace{g_{\theta}(z)}_{\hat{x}}, z) \} \right] $$

Once a Bi-GAN is trained, the $g_{\theta^*}(z)$ is used for generation & $E_{\phi^*}(x)$ is used for inversion.

It can be shown that, the optima of $L_{Bi-GAN}$ is achieved when,
$$ P_{\hat{z}x} = P_{z\hat{x}} \text{ where, } $$
$$ P_{\hat{z}x} = \int_x P_x(x) \int_{\hat{z}} P_{\phi}(\hat{z}|x) d\hat{z} dx $$
$$ P_{z\hat{x}} = \int_z P_z(z) \int_{\hat{x}} P_{\theta}(\hat{x}|z) d\hat{x} dz. $$
