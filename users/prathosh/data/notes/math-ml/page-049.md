---
title: "Mathematical Foundations of ML class notes — page 49"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 49
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

In MAP estimate, $\theta_{MAP}$ is taken to be the mode of $P_{\theta|x}$

In the above case,
$$ \theta_{MAP} = \frac{\sum_{i=1}^n x_i + \alpha - 1}{n + \alpha + \beta - 2} $$

$$ \theta_{ML} = \frac{\sum_{i=1}^n x_i}{n} $$

---

**Non-parametric Density Estimation**

These methods can evaluate the density function at a point w/o making any parametric fn. form assumption.

Suppose $P_x$ is the density fn. that is being evaluated
$$ x \in \mathbb{R}^d, $$

Let R denote a "region" on the support of $P_x$.
