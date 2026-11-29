---
title: "Mathematical Foundations of ML class notes — page 72"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 72
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Reg-ERM:
$$
\hat{h}_{\theta}^{*}(x) = \underset{h_{\theta}}{argmin} \frac{1}{N} \sum_{i=1}^{N} L(h_{\theta}(x_i), y_i)
$$
$$
\text{subject to } \Omega(\theta) < K.
$$
where $K \in \mathbb{R}^{+}$

**To solve reg-ERM;**
$$
\hat{R}_r(\theta) = \frac{1}{N} \sum_{i=1}^{N} L(h_{\theta}(x_i), y_i) + \lambda(\Omega(\theta) - K) \quad \text{<-- reg const.}
$$
$h_{\theta}^{*} = \underset{\theta}{argmin} \hat{R}_r(\theta)$, solve analytically or numerically.

**Choices for $\Omega(\theta)$**

i) $\Omega(\theta) = ||\theta||_p$
$||\theta||_2$ : $L_2$-reg | Ridge
$||\theta||_1$ : $L_1$-reg | Lasso

ii) $\Omega(\theta) = exp(-\theta)$
