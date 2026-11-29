---
title: "Mathematical Foundations of ML class notes — page 31"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 31
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

writing the lagrangian,

$$ \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{M} z_i^j \log P_j + \lambda \left(\sum_{j=1}^{M} P_j - 1\right) $$
$$ + \alpha(p_j-1) + \beta(-p_j) $$

after solving the above problem,

$$ P_j^* = \frac{\text{No. of times } a_j \text{ as occured}}{N} $$
$$ = \frac{\sum_{i=1}^{N} z_i^j}{N} $$

---

**Density Estimation for Mixture distributions.**

[Figure: A plot showing a mixture distribution (black curve) as the sum of two component distributions (red curves). The x-axis is labeled x and the y-axis is labeled Px.]
