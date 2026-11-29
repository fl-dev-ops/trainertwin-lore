---
title: "Deep Generative Models (GenAI, IITM) class notes — page 34"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 34
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Figure: A block diagram of a generator. Input z goes into a block G_θ(z), which outputs x̂ ~ p_θ. The block is labeled "generator".]

[Figure: A block diagram of a critic. Inputs x̂ and x go into a block T_w(x), which outputs T_w(x). The block is labeled "Critic".]

$T_w(x)$ has to be made 1-Lipschitz.

Normalize the weights of $T_w$ s.t $||w||_2=1$ after each gradient step.

**Conclusion :** Training a WGAN is more stable compared to that of a naive-GAN.
