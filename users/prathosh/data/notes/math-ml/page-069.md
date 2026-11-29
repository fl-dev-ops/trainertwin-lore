---
title: "Mathematical Foundations of ML class notes — page 69"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 69
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Bias & Variance in practice**

Example:
$x \in \mathbb{R}$, $y \in \mathbb{R}$,

$y = ax^2 + b + \epsilon \quad \epsilon \sim N(0, I)$
$a, b \in \mathbb{R}^+$

[Figure: A 2D plot with x and y axes, showing scattered data points that follow a parabolic trend.]

1) $h_1(x) = 2 \quad \forall x$
Bias: High
var: 0

2) $h_2(x_i) = y_i \quad \forall x_i \text{ in } D$: lookup table
Bias: 0, $h_2(x_i) = 0$ otherwise
var: high.
