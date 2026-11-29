---
title: "Mathematical Foundations of ML class notes — page 22"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 22
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

We know, $\hat{R}(h) \rightarrow R(h)$ : LLNs.

However, $\hat{h}(x)$ may not converge to $h^*(x)$.

Central question : When would $\hat{h}(x) \rightarrow h^*(x)$?

Generalization.

**Example of ERM for a Regression problem.**

Given $D = \{(x_i, y_i)\}_{i=1}^N \sim$ iid $P_{xy}$

$x_i \in \mathbb{R}^d$, $y \in \mathbb{R}$

suppose $h_\theta(x)$ comes from a family of parametric functions, parameterized by $\theta$.

$h_\theta(x) = \theta^\top x \quad h_\theta(x) = e^{\theta^\top x}$

Define Loss fn, mean sq. error

$$
\hat{R}(h_\theta) = \frac{1}{N} \sum_{i=1}^N [h_\theta(x_i) - y_i]^2
$$

$\theta^* = \underset{\theta}{\operatorname{argmin}} \hat{R}(h_\theta)$
