---
title: "Mathematical Foundations of ML class notes — page 89"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 89
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Mercer's theorem**: suppose $\bar{K}$ is an nxn matrix with $\bar{K}_{ij} = k(x_i, x_j)$
If $\bar{K}$ is PSD $\forall D$, then $k$ is a valid kernel. (One that corrs. to a proj. $\phi$).

**Examples of valid kernels.**

i) poly. kernel : $K_p(x_1, x_2) = (1+x_1^T x_2)^p$

ii) sigmoid kernel : $K_s(x_1, x_2)$
$= \tanh(ax_1^T x_2 + b)$

$g(\phi(x)) = w^T \phi(x)$
$= \left[ \sum_S \mu_i y_i \phi(x_i) \right]^T \phi(x)$
$= \sum_S \mu_i y_i \tanh(ax_i^T x + b)$

iii) Gaussian Kernel :
$K_a(x_1, x_2) = e^{-\frac{\|x_1-x_2\|^2}{\sigma^2}}$
