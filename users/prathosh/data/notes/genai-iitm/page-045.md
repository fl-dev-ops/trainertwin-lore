---
title: "Deep Generative Models (GenAI, IITM) class notes — page 45"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 45
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

b) Z: continuous.
$x \in \mathbb{R}^d, z \in \mathbb{R}^k$, Auto-Encoder, $k \ll d$.
Here, $z_i|x_i$ represent a feature-vector corresponding to the given $x_i$.

Latent variable Models can also be used as generative models.

---

**General principle for Learning Latent var. Models.**

Suppose, we are given Data
$$D = \{x_i\}_{i=1}^n \sim \text{iid } P_x$$

$P_\theta(x) = \int_z P_\theta(x,z) dz$, be the lat. var. Model.

**Goal** : Estimate the model parameters $\theta$, given D.

$$\theta^* = \underset{\theta}{\text{argmin}} \left[ D_{KL}(P_x \| P_\theta) \right]$$

$$= \underset{\theta}{\text{argmin}} \left[ \int_x P_x(x) \log \frac{P_x(x)}{P_\theta(x)} dx \right]$$

$$= \underset{\theta}{\text{argmin}} \left[ \int_x P_x(x) \log P_x(x) dx - \int_x P_x(x) \log P_\theta(x) dx \right]$$
[The first term in the bracket, $\int_x P_x(x) \log P_x(x) dx$, is struck through with a note: Independent of $\theta$]
