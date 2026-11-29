---
title: "Mathematical Foundations of ML class notes — page 23"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 23
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

The above is equivalent to estimating $P_\theta(y|x)$ using ML estimation with $P_\theta(y|x) \sim N(y; h_\theta(x), I)$

---

**Equivalence between Risk minimization & Divergence Minimization (Max likelihood)**

**Question** : What function minimizes the true risk?

Consider $D = \{(x_i, y_i)\}_{i=1}^N \sim \text{iid } \mathbb{P}_{xy}$
$x_i \in \mathbb{R}^d \quad y_i \in \{0, 1\}$

$$
L(h(x), y) = \begin{cases} 0 & \text{if } h(x)=y \\ 1 & \text{otherwise} \end{cases}
$$

$$
R(h) = \underset{\mathbb{P}_{xy}}{\mathbb{E}} L(h(x), y)
$$
