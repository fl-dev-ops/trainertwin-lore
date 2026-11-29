---
title: "Deep Generative Models (GenAI, IITM) class notes — page 23"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 23
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

However, failure of the classifier neednot imply $P_x = P_\theta$.

Counter Example:

[Figure: A 2D plot showing four clusters of data points ($P_x$, $P_{\theta_1}$, $P_{\theta_2}$, $P_{\theta_3}$) and two decision boundaries ($D_{w_1}$, $D_{w_2}$), illustrating a counter-example for classifier failure.]

$D_{w_1}$ (classifier)

$x \in \mathbb{R}^2$
$x_i \in \{x_1^i, x_2^i\}$

$D_{w_2}$

$P_x = P_\theta \Rightarrow$ Classifier fails

Classifier failure $\not\Rightarrow p_x = p_\theta$

the classifier $D_w$, fails.

Hence, the classifier has to be simultaneously tweaked along with the generator.

**Formulation of classifier guided sampler**

suppose $D_w : X \to [0, 1]$

Let $D_w(x)$ represent the likelihood of the sample $x$ coming from $P_x$.
