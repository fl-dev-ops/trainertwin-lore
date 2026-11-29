---
title: "Mathematical Foundations of ML class notes — page 48"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 48
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Conjugate prior**: The prior on $\theta$, that ensures the posterior to have the same distributional form as itself.

**Example : MAP Estimate for Bernoullic**

$x \sim Ber(\theta)$

$P_{x|\theta} = \theta^x (1-\theta)^{1-x}$

$P_{\theta}(\theta) = \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\cdot\Gamma(\beta)} \theta^{\alpha-1} (1-\theta)^{\beta-1}$

where $\Gamma(\cdot)$ is the std. gamma fn. & $\alpha, \beta$ are user-choosen params.

Compute $P_{\theta|x} \propto P_{x|\theta} \cdot P_{\theta}$

$P_{\theta|x} \propto [\theta^x \cdot (1-\theta)^{1-x}] \cdot \theta^{\alpha-1} \cdot (1-\theta)^{\beta-1}$

$\propto \theta^{x+\alpha-1} \cdot (1-\theta)^{\beta-x}$
