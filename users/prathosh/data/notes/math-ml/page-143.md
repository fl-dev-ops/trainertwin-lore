---
title: "Mathematical Foundations of ML class notes — page 143"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 143
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\nu = \frac{M}{N}$
$$ P(c=1|U) = \frac{P(U|c=1) \cdot P(c=1)}{P(U|c=0) \cdot P(c=0) + P(U|c=1) \cdot P(c=1)} $$
$$ = \frac{P_\theta (\frac{N}{M+N})}{P_n (\frac{M}{N+M}) + P_\theta (\frac{N}{M+N})} $$

$$ P(c=1|U) = \frac{P_\theta}{P_\theta + \nu P_n} \quad \nu = \frac{M}{N} $$

$$ P(c=0|U) = \frac{\nu P_n}{P_\theta + \nu P_n} $$

In ML estimation, the objective is to maximize the likelihood of the posterior.
$$ l(\theta) = \sum_{i=1}^{M+N} \left[ c_i \log p(c=1|v_i) + (1-c_i) \log p(c=0|v_i) \right] $$
