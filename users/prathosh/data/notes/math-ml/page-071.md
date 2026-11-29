---
title: "Mathematical Foundations of ML class notes — page 71"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 71
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Regularization**

Regularization: Techniques to increase the model bias.

a) parameter penalty
b) Architectural restrictions
c) optimization procedures.

---

**Regularization via parameter penalty**

Recall, ERM:
$$ \hat{h}_{\theta}^*(x) = \underset{h \in H}{\operatorname{argmin}} \frac{1}{N} \sum_{i=1}^{N} L(h_{\theta}(x_i), y_i) $$

Regularized ERM:

Define a function, $\Omega(\theta): \Theta \rightarrow \mathbb{R}^+$
$\hookrightarrow$ regularizer

& define a new-objective as follows.
