---
title: "Mathematical Foundations of ML class notes — page 27"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 27
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Density Estimation**

**Recap**:
$h^*(x) = \underset{\mathcal{H}}{\operatorname{argmin}} \left[ \underset{P_{xy}}{\mathbb{E}} L(h(x), y) \right]$

for 0-1 loss, $h_B^*(y) = \begin{cases} 1 & \text{if } P_{y=1|x} > P_{y=0|x} \\ 0 & \text{otherwise} \end{cases}$

Implementing the optimal Baye's classifier demands estimating densities from data.
Eg: Give D, Estimate $P_x, P_y, P_{x|y}$
$\hookrightarrow$ class-conditional density

---

**Maximum likelihood (Minimum KL) Estimation**

Given $V = \{v_1, v_2, ..., v_N\} \sim iid P_v$,
Estimate $P_v$.

start with $P_\theta$ & $\theta = \underset{\theta}{\operatorname{argmin}} D_{KL}(P_v || P_\theta)$

$\cong \underset{\theta}{\operatorname{argmax}} \left[ \frac{1}{N} \sum_{i=1}^N \log P_\theta(v_i) \right]$
$v_i \sim iid P_v$
