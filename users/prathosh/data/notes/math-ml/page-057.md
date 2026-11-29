---
title: "Mathematical Foundations of ML class notes — page 57"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 57
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\theta^* = \operatorname{argmin}_{\theta} \frac{1}{N} \sum_{i=1}^{N} \|h_{\theta}(x_i) - y_i\|_2^2
$$
$$
= \operatorname{argmin}_{\theta} \frac{1}{N} \sum_{i=1}^{N} \|\theta^T x_i - y_i\|_2^2
$$
$$
= (X^T X)^{-1} X^T y
$$
where
[Diagram: The matrix X is shown as a stack of row vectors x_1^T, x_2^T, ..., x_n^T]
$$
X = \begin{bmatrix}
x_1^T \\
x_2^T \\
\vdots \\
x_n^T
\end{bmatrix}
$$
$$
y = [y_1, y_2, \dots, y_n]^T
$$

**Generalized Linear Models.**

In the naive linear case,
$h_\theta(x) = \theta_1 x^1 + \theta_2 x^2 + \dots \theta_d x^d$
where $x^j$ is the j$^{th}$ data dimension

Instead of linear combinations, one
can consider non-linear combinations of
data dimensions.
