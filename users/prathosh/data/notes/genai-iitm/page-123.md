---
title: "Deep Generative Models (GenAI, IITM) class notes — page 123"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 123
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

skip connect + layer norm together

if $sublayer(x)$ represent a block in the architecture (attention or FCL)

$$
output = \text{Layernorm}\left(\underbrace{x + \text{sublayer}(x)}_{\text{Residual Connect.}}\right)
$$

***

To ensure that the sequential ordering is preserved, an additional fixed temporal embedding vector is added to the input.

**Positional Encoding | Embedding :**

Sinusoidal Encoding :

suppose $j$ denotes the position in the input sequence & $i$ denotes the embedding dimen
then
$$
PE(j, 2i) = \sin\left(\frac{j}{10000^{2i/d_m}}\right)
$$
$$
PE(j, 2i+1) = \cos\left(\frac{j}{10000^{2i/d_m}}\right)
$$
