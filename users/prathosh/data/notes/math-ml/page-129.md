---
title: "Mathematical Foundations of ML class notes — page 129"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 129
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ \implies cov(z_i, z_j) = \rho \cdot \sigma^2 $$

To calculate the var. of Ensemble

$$ \bar{z} = \frac{1}{B} \sum_{i=1}^{B} z_i $$

$$ var(\bar{z}) = var\left(\frac{1}{B} \sum_{i=1}^{B} z_i\right) $$

$$ = \frac{1}{B^2} var\left(\sum_{i=1}^{B} z_i\right) $$

$$ var\left(\sum_{i=1}^{B} z_i\right) = \sum_{i=1}^{B} var(z_i) + \sum_{i \neq j} cov(z_i, z_j) $$

$$ \implies var(\bar{z}) = \rho \sigma^2 + \left(\frac{1-\rho}{B}\right) \sigma^2 $$

To reduce $var(\bar{z})$

i) Increase B
ii) reduce $\rho$ : ensure that individual hypo. are uncorrelated
