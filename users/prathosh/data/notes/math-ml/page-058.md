---
title: "Mathematical Foundations of ML class notes — page 58"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 58
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$h_\theta(x) = \theta_1(x^1)^3 + \theta_2(x^2)^4 + \dots$

The above case can be represented via pre-computed transformations.

Given $x$, defined $\hat{x} = \phi(x)$ where $\phi$ is a fixed transformation.

$$ \hat{x} = \left[ (x^1)^2 \quad (x^2)^3 \quad (x^1)^2 + (x^2)^6 \dots \right] $$

$$ \phi(x) = \left[ \phi_1(x^1) \quad \phi_2(x^1) \dots \phi_p(\text{data dim}) \right] $$

$$ \phi: X \to \hat{X} $$
$$ \mathbb{R}^d \to \mathbb{R}^p $$

$\phi$: user defined design choice.

Subsequently solve ERM with a model linear in $\phi(x)$ space.

Given D, compute transformed data
$$ \hat{D} = \left\{ \phi(x_i), y_i \right\}_{i=1}^N \quad \begin{matrix} \phi(x_i) \in \mathbb{R}^p \\ y_i \in \mathbb{R} \end{matrix} $$
