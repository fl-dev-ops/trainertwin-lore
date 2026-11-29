---
title: "Mathematical Foundations of ML class notes — page 56"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 56
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Claim**: Div. minimization & ERM are equivalent

Eg: suppose we want to estimate $p_{y|x}$
$P_{\theta}(y|x) \sim N(y; h_{\theta}(x), I)$ : Model

Max. likelihood objective:
$$ \theta^* = \underset{\theta}{\operatorname{argmin}} \left[ \frac{1}{N} \sum_{i=1}^{n} ||y_i - h_{\theta}(x_i)||_2^2 \right] $$
-> ERM with squared Error loss.

***

**Linear Family of Models**

$h_{\theta}(x) = \theta^T x + \theta_0 \quad x \in \mathbb{R}^d, y \in \mathbb{R}$
$, \theta \in \mathbb{R}^d, \theta_0 \in \mathbb{R}$

with $x = \begin{bmatrix} x \\ 1 \end{bmatrix}^T$, $h_{\theta}(x) = \theta^T x$,
$\theta \in \mathbb{R}^{d+1}$

ERM with Linear Models & sq. Error. loss.
