---
title: "Mathematical Foundations of ML class notes — page 75"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 75
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Suppose $p(\theta) \sim$ Laplacian $(\alpha)$, then
the prob. of parameters around mean
will be higher than that of Gaussian
$$ \exp(-|\theta|) $$

[Figure: A 2D plot showing elliptical loss contours, a circular L2-norm regularization region, and a diamond-shaped L1-norm regularization region.]
-> loss
-> L2-norm reg

***

**Another Example for Regularization**

Suppose $D = \{(x_i, y_i)\} \sim iid \mathbb{P}_{xy}$

Create a new-dataset as follows,
$\forall x_i \in D$,
$$ \hat{x}_i = x_i + \epsilon \quad \epsilon \sim N(0, \alpha I) $$
$$ \hat{D} = \{(\hat{x}_i, y_i)\} $$
