---
title: "Mathematical Foundations of ML class notes — page 26"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 26
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

for the case of $h_B(x)$,

$$R(h) = \int_{S_1} P_{y=0} P_{x|y=0} dx + \int_{S_0} P_{y=1} P_{x|y=1} dx$$

$$h_B = \begin{cases} 1 & \text{if } P_{y=1|x} > P_{y=0|x} \Rightarrow P_{x|y=1} P_{y=1} > P_{x|y=0} P_{y=0} \\ 0 & \text{if } P_{x|y=0} P_{y=0} \ge P_{x|y=1} P_{y=1} \end{cases}$$

$$\Rightarrow R(h_B) = \int_{\mathbb{R}^d} \min \left( P_{y=0} P_{x|y=0}, P_{y=1} P_{x|y=1} \right) dx$$

**Boxed:** $\therefore R(h_B) < R(h) \quad \forall h \in \mathcal{H}$

$$\mathbb{E}_{y|x} = \underset{h}{\text{argmin}} \underset{P_{xy}}{\mathbb{E}} \left[ (h(x)-y)^2 \right]$$
