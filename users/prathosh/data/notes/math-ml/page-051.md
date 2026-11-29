---
title: "Mathematical Foundations of ML class notes — page 51"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 51
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

If R is small enough,
$$ \frac{K}{n} = P_x(x) \cdot V \quad \text{where} $$
V is the "volume" of the region.

$$ \Rightarrow $$
**Boxed:** $$ P_x(x) = \frac{K}{n \cdot V} $$

Two ways to construct NP density Estimator,
fix V & count K
fix K & grow V to encompass k points.

**Parzen Window Estimates**

Fix V & count K, to evaluate density.

Suppose we want to evaluate the density fn at a point x.

Let R be a d-dimensional hypercube around x with length h.
$$ V = h^d $$
