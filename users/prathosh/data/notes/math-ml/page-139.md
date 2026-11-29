---
title: "Mathematical Foundations of ML class notes — page 139"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 139
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Cross-validation**

Data set

[Diagram: A dataset bar split into three parts: a large 'Train' part, a smaller 'Val' part, and a smaller 'Test' part. 'i=1' is at the start of the Train part, 'N' is at the end of the Test part. An arrow points down from 'Train' to 'param'. An arrow points down from 'Val' to 'hparam'. An arrow points from 'Test' to 'report metrics'.]

K-fold cross-validation.

---

**Un-supervised Learning**

Estimate the marginals.

Given $D = \{x_i\}_{i=1}^N \sim \text{iid } \mathbb{P}_x$

Estimate $\mathbb{P}_x$.

$P_\theta(x)$ : model distribution in unsuper. lear. is taken to be a lat. var. model.

$P_\theta(x) = \sum_z P_\theta(x, z) \text{ or } \int_z P_\theta(x, z) dz$
