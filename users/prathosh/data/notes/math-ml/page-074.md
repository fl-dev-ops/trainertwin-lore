---
title: "Mathematical Foundations of ML class notes — page 74"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 74
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\propto \log p(y|x,\theta) + \log p(\theta)$

$\propto -\frac{1}{N} ||y_i - h_\theta(x_i)||_2^2 - ||\theta||_2^2$

In prob. treatment;

$\theta^* = \underset{\theta}{\operatorname{argmax}} \ l_r(\theta)$

$= \underset{\theta}{\operatorname{argmin}} \ -l_r(\theta)$

$= \underset{\theta}{\operatorname{argmin}} \ \frac{1}{N} \sum_{i=1}^{N} ||y_i - h_\theta(x_i)||_2^2 + ||\theta||_2^2$

$= \hat{R}_r(\theta), \text{ with } \Omega(\theta) = ||\theta||_2^2$

$\Rightarrow$ Reg ERM with $||\theta||_2$ as regularizer is Bayesian estimate with a Gaussian prior.

[Figure: A plot of two prior distributions p(theta) vs theta. A wider Gaussian prior in black is labeled "L2 with Gauss. prior". A more peaked Laplace prior in red is labeled "L1 with Lap. prior".]
$p(\theta)$
$\rightarrow L_2$ with Gauss. prior.
$\rightarrow \theta$
$\hookrightarrow L_1$ with Lap. prior.
