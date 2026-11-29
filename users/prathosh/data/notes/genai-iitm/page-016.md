---
title: "Deep Generative Models (GenAI, IITM) class notes — page 16"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 16
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Implementing VDM for Generative Modeling**

[Figure: A block diagram showing a generator network and a discriminator network. The generator $g_\theta(z)$ takes a sample $z$ from a normal distribution and produces a sample $\hat{x}$. Both $\hat{x}$ and a real sample $x$ are fed into the discriminator/critic network $T_\omega(x)$.]

$z \sim \mathcal{N}(0, I) \rightarrow g_\theta(z) \rightarrow \hat{x} \sim P_\theta(\bar{x})$
Generator Network

$x \rightarrow T_\omega(x) \rightarrow T_\omega(x)$
Critic / Discriminator Network

$$
J(\theta, \omega) = \left[ \mathbb{E}_{P_x} T_\omega(x) - \mathbb{E}_{P_\theta} f^*(T_\omega(x)) \right]
$$

$\theta^*, \omega^* = \underset{\theta}{\text{argmin}} \underset{\omega}{\text{max}} J(\theta, \omega)$
$\rightarrow$ Saddle point optimization.
Adversarial problem.

---

$T_\omega(x) : \mathcal{X} \rightarrow \text{dom} f^*$

$T_\omega(x) = \sigma_f(V_\omega(x))$ where

$\sigma_f$ is a f-divergence specific activation
$V_\omega(x) : \mathcal{X} \rightarrow \mathbb{R}$, $\sigma_f(v) : \mathbb{R} \rightarrow \text{dom} f^*$

[Figure: A block diagram showing the structure of $T_\omega(x)$. An input $x$ goes into a block $V_\omega(x)$ (a linear layer) which outputs a real number. This number then goes into an activation function $\sigma_f$ to produce the final output.]

$x \rightarrow V_\omega(x) \rightarrow \mathbb{R} \rightarrow \sigma_f \rightarrow$
$\qquad \qquad \searrow \text{linear layer}$ $\qquad \qquad \uparrow \text{f-div specific activation}$

$V_\omega() \quad \sigma_f()$
$X \rightarrow \mathbb{R} \rightarrow \text{dom} f^*$

$T_\omega(x) : \mathcal{X} \rightarrow \text{dom} f^*$
