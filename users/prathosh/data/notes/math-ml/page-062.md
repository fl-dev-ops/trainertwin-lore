---
title: "Mathematical Foundations of ML class notes — page 62"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 62
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**ERM with logistic regression.**

$$
\theta^* = \underset{\theta}{\operatorname{argmin}} \frac{1}{N} \sum_{i=1}^{N} \left| \operatorname{softmax}(\theta x) - y \right|_2^2
$$

The above optimization problem can't be solved analytically.

Solve it numerically, typically using 1st order grad. descent.

**Gradient descent Method**

Suppose there is a function $\hat{R}(\theta)$ which needs to be optimized.

$\hat{R}(\theta)$ is a scalar function of parameters $\theta \in \mathbb{R}^p$

Grad. descent does it iteratively

Initialize $\theta^0$
