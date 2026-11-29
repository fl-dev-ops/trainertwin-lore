---
title: "Mathematical Foundations of ML class notes — page 144"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 144
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ = \sum_{i=1}^{N} \log h_\theta(x_i) + \sum_{i=1}^{M} \log [1-h_\theta(y_i)] $$
where
$$ h_\theta = \frac{1}{1+\nu \exp(-f_\theta)} $$
where
$$ f_\theta(u) = \log p_\theta(u) - \log p_n(u) $$

---

**NCE Estimator:**

Consider an Estimator $J(\theta)$ as follows:
$$ J_{NCE}(\theta) = \mathbb{E}_{P_x} \left[ \log h_\theta(x) \right] + \nu \mathbb{E}_{P_n} \left\{ \log [1-h(y)] \right\} $$
where
$$ h_\theta(x) = \frac{1}{1+\nu \exp(-f_\theta(u))} $$
$$ f_\theta(u) = \log p_\theta(u) - \log p_n(u) $$

**Thm:** $J_{NCE}(\theta)$ attains a maximum for that $\theta$ for which $f_\theta(x) = \log p_x(x) - \log p_n(y)$.
