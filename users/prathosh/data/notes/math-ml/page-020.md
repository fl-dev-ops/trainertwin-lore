---
title: "Mathematical Foundations of ML class notes — page 20"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 20
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Risk Minimization Framework**

Given Data $D = \{(x_i, y_i)\}_{i=1}^N \sim \text{iid } P_{xy}$

$x \in \mathbb{R}^d \quad y \in \mathbb{R}^k / \{1, 2, 3, \dots, k\}$

Goal is to estimate a hypothesis fn.

$h: \mathcal{X} \to \mathcal{Y} \quad, h \in \mathcal{H}$: set of all functions from $\mathcal{X} \to \mathcal{Y}$.

Quantify the "goodness" of an $h(x)$.

Define a notion of Loss-function L.
$L: \mathcal{Y} \times \mathcal{Y} \to \mathbb{R}^+$

$L(h(x), y) \to \mathbb{R}^+$

Eg: a) $L(h(x), y) = ||h(x) - y||_2^2$ : sq. error loss

b) $L(h(x), y) = \begin{cases} 0 & \text{if } h(x) = y \\ 1 & \text{if } h(x) \neq y \end{cases}$ : zero-one loss
