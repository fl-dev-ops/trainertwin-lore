---
title: "Mathematical Foundations of ML class notes — page 21"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 21
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Extending the loss fn for the population.

Define $R(h) \triangleq \underset{P_{xy}}{\mathbb{E}} L(h(x), y)$ : Risk function.

problem : Estimate $h^*(x)$
$$h^*(x) = \underset{h \in \mathcal{H}}{\text{argmin}} \left[ \underset{P_{xy}}{\mathbb{E}} L(h(x), y) \right]$$

Risk-minimization framework.

True risk function can't be minimized
$\therefore P_{xy}$ is unknown.

$\therefore$ Consider a surrogate

$\hat{R}(h) \triangleq \frac{1}{N} \sum_{i=1}^{N} L(h(x_i), y_i)$ : Empirical Risk

**Boxed:** $\hat{h}^*(x) = \underset{h \in \mathcal{H}}{\text{argmin}} \hat{R}(h)$
$x_i, y_i$ iid $P_{xy}$

**Empirical Risk Minimization (ERM)**
