---
title: "Deep Generative Models (GenAI, IITM) class notes — page 28"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 28
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Wasserstein's GANS**

f-divergence minimization leads to unstable training.

**Question** : What makes GAN training unstable?

**Manifold hypothesis** : Distributions of real data (such as images) lie over a lower-dim manifold in the ambient space. ($\mathbb{R}^d$)
↓
(lower dimension subspace)

[Figure: A 28x28 grid representing an image. An arrow points to the top-left pixel with the annotation: pixel, $p_{ij}=1$ if toss is heads, $=0$ if toss is tails.]

[Figure: Two blocky, pixelated images. The left one resembles the letter 'A', the right one resembles the letter 'B'.]

All the images generated via the above random experiment $\{0,1\}^{784}$

Recall that $P_x$ (real) & $P_\theta$ (& the generated) are distributions over $\mathbb{R}^d$.

Since the real & the generated data lie on lower dimensional manifolds, supports of $P_x$ & $P_\theta$, will not be alligned with a very prob.
