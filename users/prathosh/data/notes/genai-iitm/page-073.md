---
title: "Deep Generative Models (GenAI, IITM) class notes — page 73"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 73
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Denoising Diffusion probabilistic Models.
(Diffusion Models / DDPMs)

Given Data $D = \{x_0\} \sim p_{x_0}$ (data distribution)

**Goal**: To learn to sample from $p_{x_0}$. (Gen. AI)

DDPMs are latent variable Generative Models seen as special case of hierarchical VAEs.

Recall, in a VAE,

[Diagram: A flow chart showing the VAE process. Data X goes through an Encoder q(z|x) to become latent variable Z, which then goes through a Decoder p(x|z) to become Data X again.]
$$
\underset{\text{Data}}{X} \xrightarrow[\text{q(z|x)}]{\text{Enc.}} \underset{\text{latent}}{Z} \xrightarrow[\text{p(x|z)}]{\text{Dec.}} \underset{\text{Data}}{X}
$$

In a HVAE, there are multiple latent spaces.

$X \rightarrow Z_1 \rightarrow Z_2 \rightarrow Z_3 \rightarrow \dots \rightarrow Z_T$ (Encoding)

$Z_T \rightarrow Z_{T-1} \rightarrow Z_{T-2} \rightarrow \dots \rightarrow X$ (Decoding)

A DDPM is a h-VAE, with the following properties:

a) There are multiple latent spaces.
$Z_1, Z_2, \dots, Z_T$
