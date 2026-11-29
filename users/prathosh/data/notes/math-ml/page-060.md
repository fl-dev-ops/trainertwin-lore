---
title: "Mathematical Foundations of ML class notes — page 60"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 60
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$h_\theta(x) = \theta^T x$, with this the range space of $h_\theta(x)$ won't be $Y$.

$h_\theta(x) = \sigma(\theta^T x)$

where $\sigma(t) = \frac{1}{1+e^{-t}} \in [0, 1]$

sigmoid function.

final classifier
$$
h(x) = \begin{cases} 1 & \text{if } h_\theta(x) > \tau \\ 0 & \text{otherwise} \end{cases}
$$

**For K-class classification.**
$x \in \mathbb{R}^d \quad y \in \{0, 1, 2, \dots, k-1\}$

define $h_\theta(x) = \underset{k \times d}{\theta} \underset{d \times 1}{x}$

$\theta \in \mathbb{R}^{k \times d}$
