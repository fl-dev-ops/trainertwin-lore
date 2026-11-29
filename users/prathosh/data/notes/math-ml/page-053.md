---
title: "Mathematical Foundations of ML class notes — page 53"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 53
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Nearest Neighbour Estimates**

non-parametric Estimate where
fix K & grow V.
$P_x(x) = \frac{k}{nV}$

**Example use case** : m-class classification.

Bayes Classifier with Nearest Neighbour
density Estimate for $P_{y|x}$.

Suppose we want to estimate the
class of a sample x.

we place a volume V around x &
capture K-samples.

Let $K_i$ be the number of points
within the volume V corresponding
to the $i^{th}$ class.

$$ \sum_{i=1}^{m} K_i = K $$
