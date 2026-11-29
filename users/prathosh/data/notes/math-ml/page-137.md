---
title: "Mathematical Foundations of ML class notes — page 137"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 137
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Now, the loss function is,
$$ \underset{h, \alpha}{\operatorname{argmin}} \left\{ \sum_{i=1}^{N} w_i^m \cdot \exp \left[-y_i \cdot \alpha \cdot h(x_i) \right] \right\} $$

$$ = e^{-\alpha} \sum_{i: y_i=h(x_i)} w_i^m + e^{\alpha} \sum_{i: y_i \neq h(x_i)} w_i^m $$

The above will be minimized by an $h(x)$ that would minimize the sum of weights on the mis-classified points.

**To get optimal classifier weights ($\alpha_m$)**
Let
$$ W = \sum_{i=1}^{N} w_i^m $$

by definition, we have
$$ \epsilon_m = \frac{1}{W} \sum_{y_i \neq h(x_i)} w_i^m $$
