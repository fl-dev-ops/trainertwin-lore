---
title: "Mathematical Foundations of ML class notes — page 2"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 2
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Machine Learning
probabilistic view point.

$X$: domain set (Input)

$Y$: Range set (output)

Given pairs $D = \{(x_1, y_1), (x_2, y_2), ..., (x_N, y_N)\}$

where $x_i, y_i$ is a pair of observation.

Assume that $\exists$ a function $f: X \to Y$
$f(x_i) = y_i$

The underlying function "f" is unknown.

**Boxed:** Given D, find f

start with some initial guess on f
"refine" the guess using D (data)

---

Consider $x_i$ to be x-ray images.

[Diagram: a grid representing a p x q image, showing how it can be vectorized by stacking its columns (1st col, 2nd col, ..., pth col). A single pixel is marked with the range 0-255.]

pq-sized vector.
$\mathbb{R}^{pq}$ - a point in $\mathbb{R}^{pq}$ dim.
