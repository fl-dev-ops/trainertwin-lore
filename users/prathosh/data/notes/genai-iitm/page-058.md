---
title: "Deep Generative Models (GenAI, IITM) class notes — page 58"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 58
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Examples of Reparameterization**:

a) $q_\phi(z|x) = N(z; \mu_\phi(x), \Sigma_\phi(x))$

[Figure: A block diagram where an input 'x' goes into a trapezoidal block labeled '$q_\phi(z|x)$'. Two outputs emerge: '$\mu_\phi(x)$' and '$\Sigma_\phi(x)$'. A large curly brace on the right groups these two outputs with the text "parameters of $q_\phi(z|x)$ for a given input x.".]

Let $\epsilon \sim N(0, I)$, then
$z = \mu_\phi(x) + \Sigma_\phi(x).\epsilon = g(\epsilon)(\mu+\Sigma\epsilon)$
$z \sim N(z; \mu_\phi(x), \Sigma_\phi(x))$

b) **Inverse CDF Method.**

suppose $z$ is a RV & $F_z(z)$ denotes its CDF.
$z = F_z^{-1}(\epsilon)$, $\epsilon \sim U[0,1]$
$g(\epsilon) = F_z^{-1}$ (Inverse CDF),
$\epsilon \sim \text{uniform} [0,1]$
