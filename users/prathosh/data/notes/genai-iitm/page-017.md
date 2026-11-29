---
title: "Deep Generative Models (GenAI, IITM) class notes — page 17"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 17
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
J(\theta, \omega) = \mathbb{E}_{P_x}[\underbrace{\sigma_f(V_\omega(x))}_{T_\omega(x)}] - \mathbb{E}_{P_\theta}[f^*(\sigma_f(V_\omega(x)))]
$$

**Generative Adversarial Networks (GANs)**

for GANs, the f-divergence is as follows:
$$
f(u) = u \log u - (u+1) \log(u+1) \quad (\text{similar to JSD})
$$
$$
f^*(t) = - \log(1 - \exp(t)), \quad \text{dom } f^* = \mathbb{R}^-
$$
$$
\sigma_f(v) = - \log(1+e^{-v})
$$

$$
J(\theta, \omega) = \mathbb{E}_{P_x}[\sigma_f(V_\omega(x))] - \mathbb{E}_{P_\theta}[f^*(\sigma_f(V_\omega(x)))]
$$
$$
J_{GAN}(\theta, \omega) = \mathbb{E}_{P_x}[\log D_\omega(x)] + \mathbb{E}_{P_\theta}[\log(1-D_\omega(x))]
$$
where $D_\omega(x) = \frac{1}{(1+e^{-V_\omega(x)})}$ : sigmoid function

[Diagram: A block diagram of a Generative Adversarial Network (GAN) showing the generator $G_\theta(z)$ and the discriminator $D_\omega(x)$, which is composed of a function $V_\omega(x)$ followed by a sigmoid function.]
