---
title: "Mathematical Foundations of ML class notes — page 36"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 36
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$F_{\theta}(q)$ is now computable : it has "sum of log" type terms.

$F_{\theta}(q)$ is a lower bound on $l(\theta)$
log likelihood <- Evidence.

**Evidence Lower bound** (ELBO).

**New optimization problem:**

$\theta^* = \underset{\theta}{argmax} \ l(\theta)$ : original

$\hat{\theta}^*, q = \underset{\theta, q}{argmax} \ F_{\theta}(q)$ : modified optimization

**Question** : What choice of $q(z)$ would make the ELBO tight ?

Consider

$$l(\theta) - F_{\theta}(q) = \log P_{\theta}(x) - \sum_z q(z) \log \frac{P_{\theta}(x,z)}{q(z)}$$
