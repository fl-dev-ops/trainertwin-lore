---
title: "Deep Generative Models (GenAI, IITM) class notes — page 52"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 52
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Variational Auto-Encoders (VAE)**

Latent variable Models:

Given $D = \{x_i\}_{i=1}^n \sim$ iid $p_x$, $x_i \in \mathbb{R}^d$

Lat. var. Model $p_\theta(x) = \int_z p_\theta(x,z) dz$, $z \in \mathbb{R}^k$
$K \ll d$

$\theta^* = \underset{\theta}{\operatorname{argmin}} D_{KL}(p_x || p_\theta)$
$= \underset{\theta}{\operatorname{argmax}} \mathbb{E}_{p_x} \log p_\theta(x)$ : Intractable

Alternate problem using a lower bound on $\log p_\theta(x)$.

$\theta^* = \underset{\theta}{\operatorname{argmax}} J_\theta(q)$,

$J_\theta(q) = \mathbb{E}_{q(z|x)} \log \frac{p_\theta(x,z)}{q(z|x)} \le \log p_\theta(x)$.

**Goal of a Neural Lat. var. Model:**

a) Learn a Lat. var. Model with unknown $p_\theta(z|x)$.
b) Enable sampling | generation from $p_\theta(x|z)$.
c) Enable posterior Inference, compute | Estimate $q(z|x)$.
