---
title: "Mathematical Foundations of ML class notes — page 59"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 59
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\hat{\theta}^* = \underset{\hat{\theta}^*}{\operatorname{argmin}} \frac{1}{N} \sum_{i=1}^{N} \left\|(\hat{\theta})^\top \phi(x_i) - y_i\right\|_2^2
$$
$$
= (\Phi^\top \Phi)^{-1} \Phi^\top Y
$$
where
$$
\Phi = \begin{bmatrix} \phi(x_1)^\top \\ \phi(x_2)^\top \\ \vdots \\ \phi(x_n)^\top \end{bmatrix}
$$

Eg: $x \in \mathbb{R}, y \in \mathbb{R}$
$$
\phi(x) = [1 \ x \ x^2]
$$
ERM with $\theta^\top \phi(x)$ is same as
ERM with $a_1 x + a_2 x^2 + 1$.

---

**Linear Models for Classification.**

$$
D = \{x_i, y_i\}_{i=1}^n \sim \text{iid} \ P_{xy}
$$
$x_i \in \mathbb{R}^d, \ y_i \in \{0, 1, 2 .. K\}$

$h_\theta(x) : \mathcal{X} \to \mathcal{Y}$
