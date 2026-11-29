---
title: "Mathematical Foundations of ML class notes — page 73"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 73
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Equivalence b/w Reg-ERM & MAP Estimates**

Recall,

In Map-estimate we seek;
$$ p(\theta|x,y) \propto p(y|x,\theta) \cdot p(\theta) $$

consider an Example where
$$ p(y|x,\theta) \sim \mathcal{N}(y; h_\theta(x), I) $$

$$ l(\theta) = \frac{1}{N} \sum_{i=1}^{N} \log p(y_i|x_i, \theta) $$
$$ \propto -\frac{1}{N} \sum_{i=1}^{N} \| y_i - h_\theta(x_i) \|_2^2 $$

suppose $p(\theta) = \mathcal{N}(\theta; 0, I)$

$$ p(\theta|y,x) \propto p(y|x,\theta) p(\theta) $$
$$ l_c(\theta) \propto \log p(\theta|y,x) $$
