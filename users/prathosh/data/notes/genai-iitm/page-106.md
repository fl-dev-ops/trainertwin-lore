---
title: "Deep Generative Models (GenAI, IITM) class notes — page 106"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 106
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

A DDPM is constructed on the space of $z_0$.

During inference, to generate a novel point from $p(x_0)$, first sample a novel point from the latent space with reverse diffusion, $z_{novel}$ & $x_{novel} = D_{\theta^*}(z_{novel}) \sim p(x_0)$.

---

**Denoising Diffusion Implicit Models (DDIMs)**

DDPMs are slow in sampling ($T=1000$s) & cannot be used for deterministic posterior Inference.

The forward process is stochastic.
$$ x_t = \sqrt{\alpha_t} x_0 + \sqrt{1-\alpha_t} \epsilon_t \quad \epsilon_t \sim N(0,I) $$

=> Given an $x_0$, running the forward process multiple times leads to different $x_T$ (final latent representation for $x_0$)

=> There does not exist a single | unique $x_T$
