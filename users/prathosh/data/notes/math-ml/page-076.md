---
title: "Mathematical Foundations of ML class notes — page 76"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 76
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**claim:** ERM on $\hat{D} \equiv$ R-ERM on D

---

**Revisiting Gradient Descent**

$$ \hat{R}(\theta) = \frac{1}{N} \sum_{i=1}^{N} L(h_{\theta}(x_i), y_i) $$

Grad-descent:
$$ \theta^{t+1} \leftarrow \theta^t - \beta \nabla_{\theta} \hat{R}(\theta) $$

Alter the Grad-descent:

Define $\hat{R}_B(\theta) = \frac{1}{B} \sum_{i=1}^{B} L(h_{\theta}(x_i), y_i)$
where $B \ll N$
& $x_i \in D_B$ where
$D_B \subset$ B-length subset of D.

$$ \theta^{t+1} \leftarrow \theta^t - \beta \nabla_{\theta} \hat{R}_B(\theta) $$

**Stochastic Grad descent (SGD)**
