---
title: "Mathematical Foundations of ML class notes — page 47"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 47
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Assume the parameter $\theta$ to be a Rv & model the prior belief in its distribution.

In the previous example for Ber, RV.

$P_\theta(\theta)$

[Figure: A plot of a prior distribution $P_\theta(\theta)$ vs $\theta$, with $\theta$ ranging from 0 to 1. The distribution is unimodal, peaking around 0.5.]

---

Suppose $x \sim P_x$

$\theta \sim P_\theta$ : prior on param

compute

$P_{\theta|x}() \propto P_\theta(\theta) \cdot P_\theta(x|\theta)$

How to use $P_{\theta|x}$ ?

**MAP Estimate** : Take the mode of $P_{\theta|x}$ as the estimate for $\theta$.
