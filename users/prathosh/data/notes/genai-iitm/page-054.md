---
title: "Deep Generative Models (GenAI, IITM) class notes — page 54"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 54
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

How to represent probability distributions via Neural Networks?

a) Deterministic representation.
GAN generator

[Diagram: An input $z \sim N(0, I)$ goes into a box labeled $g_{\theta}(z)$, which outputs $\hat{x} \sim p_{\theta}(\hat{x})$.] outputs the samples from the dist. that it models.

[Diagram: An input $x$ goes into a box labeled "classifier", which outputs $y|x \sim p(y|x)$.]

b) probabilistic representation.

[Diagram: An input $x$ goes into a box labeled $q_{\phi}(z|x)$, which outputs parameters.]
parameters of $q(z|x)$
outputs the parameters of the distribution that it models, but not the samples from it.

In a vartional Auto-Encoder, the distributions $q(z|x)$ & $p(x|z)$ are represented using probabilistics NNs.
