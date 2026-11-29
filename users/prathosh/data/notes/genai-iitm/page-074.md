---
title: "Deep Generative Models (GenAI, IITM) class notes — page 74"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 74
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

b) The dimensionality of the latent spaces is same as that of the data space.
$dim(z_t) = dim(x) \quad \forall t$

c) The Encoding procedure is fixed or non-learnable unlike a VAE.

VAE : $q_\phi(z|x)$ : $\phi$ is a NN that learned
DDPM : $q(z|x)$ : is fixed & not learnable.
VAE : both Encoding & Decoding are learned
DDPM : only decoding is learned.

***

**DDPM Formulation**

**Notations :**
Data variable is denoted by $x_0$ ($x$)
Latent space : $x_1, x_2, \dots, x_T$ ($z_1, z_2, \dots, z_T$)

(not be to confused with previous notations where $x_1, x_2, \dots$ were data points)
In the DDPM literature, $x_0$ : data point
$x_1, x_2, \dots, x_T$ : latent spaces/vectors.
