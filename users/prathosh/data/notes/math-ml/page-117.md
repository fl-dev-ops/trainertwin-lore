---
title: "Mathematical Foundations of ML class notes — page 117"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 117
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\hat{t}(i, 2t) = \sin\left(\frac{i}{N^{2t/d}}\right)
$$
$$
\hat{t}(i, 2t+1) = \cos(\quad)
$$
$$
\hat{x}_i = x_i + \hat{t}_i
$$

---

**Transfer Learning**

Given $x \in \mathbb{R}^d$, $y \in \mathbb{R}$,

suppose $g_\phi(x): X \to Y$

$g_{\phi^*}(\cdot)$ is a NN, learned via ERM
$\hookrightarrow$ "pre-trained NN"

since $g_\phi(\cdot)$ is a composite function,
the outputs can be tapped from any layer

$z = g_{\phi^*}(x)|_{layer=l}$, Embedding of x from $g_{\phi^*}$

use z for any further down-stream tasks.
