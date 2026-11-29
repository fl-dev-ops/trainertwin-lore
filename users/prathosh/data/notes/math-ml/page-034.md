---
title: "Mathematical Foundations of ML class notes — page 34"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 34
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Latent Variable Models.**

Given $D = \{x_1, x_2 .. x_N\} \sim iid \ P_x$
$x_i \in \mathbb{R}^d$

Introduce another RV into the system that is un-observed (hidden/latent RV)

Mathematically, $\forall x_i \subset D$, define $z_i \in \mathbb{R}^K$
$K \ll d$ with a distribution of its own.
X & Z are assumed to be correlated.

Z can be continuous | discrete.

With this a latent var. model is defined as
$p_\theta(x) = \sum_z p_\theta(x, z)$ if $Z$ is discrete
$= \int_z p_\theta(x, z) dz \quad z$ is conti.

**ML Estimation for Latent variable Models.**

For a lat. variable model both the Model parameters & the density over the lat. var needs to be estimated.
