---
title: "Mathematical Foundations of ML class notes — page 141"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 141
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Noise-Contrastive Estimation**

Given Data $D = \{x_1, x_2, ..., x_N\}$, $x \in \mathbb{R}^d$
$$ \sim iid P_x, $$
Estimate $P_x$.

**Question** : Can a classification framework be used to estimate the marginal!

start by assuming $P_x \in P_\theta$ where $\theta$ are parameters.

In ML estimation, $P_\theta$ is estimated by $\theta^* = \underset{\theta}{\text{argmin}} D_{KL}(P_x || P_\theta)$

In NCE, Assume
$$ P_\theta = \frac{P_\theta'}{Z} $$
where $Z$ is the normalization constant.
$$ P_\theta' : \mathbb{R}^d \rightarrow \mathbb{R}^+ \quad z = \int_x P_\theta' dx $$
