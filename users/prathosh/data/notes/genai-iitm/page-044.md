---
title: "Deep Generative Models (GenAI, IITM) class notes — page 44"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 44
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Latent Variable Models**

Data $D = \{x_1, x_2, \dots, x_n\} \sim \text{iid } p_x$

Suppose $p_\theta$ denotes a parametric model.

**Boxed:**
Definition of a latent variable Model.
$p_\theta(x) = \sum_z p_\theta(x,z)$ or $p_\theta(x) = \int_z p_\theta(x,z) dz$
$\uparrow$ $\uparrow$
If $z$ is discrete $\quad$ If $z$ is continuous.

$Z$: Latent | Hidden | unobserved R.V.

Typically, $Z$ is jointly estimated along with the model parameters, $\theta$.

for each $x_i \in D$, we assume that there exists a $z_i$, corresponding to each $x_i$

Eg: a) $Z$ is discrete $\in \{1, 2, \dots, M\}$
$x \in \mathbb{R}^d$

for each $x_i \in D$, $z_i|x_i$ represents the latent var corresponding to $x_i$

since $z_i$ is discrete, each $x_i$ is clustered into one of $M$ catagories. : clustering.
Gaussian Mixture Models, K-means clustering.
