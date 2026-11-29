---
title: "Mathematical Foundations of ML class notes — page 131"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 131
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Gradient Boosting mechanism
---

Recall,
$$H_m(x) = H_{m-1}(x) + \alpha_m h_m(x)$$

**Goal**: Find a new learner $h_m(x)$ to minimize the risk.

$$ \underset{h, \alpha}{\operatorname{argmin}} \sum_{i=1}^N L\left(y_i, H_m(x)\right) $$

Consider
$$ L\left(y_i, H_m(x_i)\right) = L\left(y_i, H_{m-1}(x_i) + \alpha_m h_m\right) $$
$$ L\left(y_i, H_{m-1}(x_i) + \alpha_m h_m\right) \approx $$
$$ L\left(y_i, H_{m-1}(x_i)\right) + \left[ \frac{\partial L(y_i, H(x_i))}{\partial H(x_i)} \right]_{H=H_{m-1}} \cdot \alpha h(x_i) $$
↑ Taylor's series around $H_{m-1}$. $g_i$
