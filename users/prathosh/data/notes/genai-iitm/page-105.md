---
title: "Deep Generative Models (GenAI, IITM) class notes — page 105"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 105
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Latent Diffusion Models**

The basic idea: Build DMs on the latent space induced by another Encoder-Decoder Models.

Given data $x_0 \in \mathbb{R}^d \sim p(x_0)$, the first step is to learn a latent representation $z_0 \in \mathbb{R}^k$, $k \ll d$, using an Enc-Dec Model.

Eg: Construct a VQ-VAE to learn a latent space.

[Figure: A block diagram showing an input $x_0$ passing through an Encoder (Enc) to produce a latent variable $z_0$, which then passes through a Decoder (Dec) to produce a reconstructed output $\hat{x}_0$.]

Let $E_\phi$, $D_\theta$ represent the Encoder & Decoder functions, respectively.

$E_{\phi^*}$ & $D_{\theta^*}$ are trained using the original data $x_0$ or some other dataset similar to $x_0$.

All the datapoints in $\mathbb{R}^d$, are projected on to the latent space as $z_0 = E_{\phi^*}(x_0)$.
