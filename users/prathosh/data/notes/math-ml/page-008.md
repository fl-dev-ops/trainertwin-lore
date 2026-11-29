---
title: "Mathematical Foundations of ML class notes — page 8"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 8
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Distribution function completely specifies the sample space.

Typically, a "label" is taken to be another additional random variable defined on the same sample space.

In this scenario, we have two RVs, $x$ & $y$, $X \in \mathbb{R}^d$ & $Y \in \mathbb{R}^k$
$X$: data space $Y$: label space $\{1,2,3,4,5\}$

The convention is as follows:
"Learning" starts with a dataset
$$D = \{(x_1, y_1), (x_2, y_2), (x_3, y_3) \dots (x_N, y_N)\}$$
$$ \sim i.i.d \ P_{xy} $$
[Diagram showing "i.i.d" broken down: an arrow from the first "i" points to "Indepent", and a curly brace from "i.d" points to "Identically distributed".]

Independent accross data points & not data-dimensions.
