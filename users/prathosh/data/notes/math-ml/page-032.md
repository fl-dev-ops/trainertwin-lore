---
title: "Mathematical Foundations of ML class notes — page 32"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 32
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Multi-modal densities are not "well-estimated"
with uni-modal models.

soln: Try a multi-modal model.

**Mixture density function** :

Suppose $V \in \mathbb{R}^d$;

Define a mixture density
$$P_{\theta}(v) = \sum_{j=1}^{M} \alpha_j P_{\theta_j}(v)$$
$\alpha_j \in [0, 1]$ $P_{\theta_j}$ : density function.

Gaussian Mixture Model (GMM)
$$P_{\theta_j} \sim N( \ ; \theta_j)$$

GMMs are universal density
approximators for CRVs.

$P_{\theta}$
