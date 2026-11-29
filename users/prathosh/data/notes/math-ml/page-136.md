---
title: "Mathematical Foundations of ML class notes — page 136"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 136
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
h^*, \alpha^* = \underset{h, \alpha}{\operatorname{argmin}} \sum_{i=1}^{N} \left\{ \exp[-y_i H_{m-1}(x_i)] \cdot \exp[-y_i \alpha h(x_i)] \right\}
$$

Consider
$$
\sum_{i=1}^{N} \underbrace{\exp[-y_i H_{m-1}(x_i)]}_{\substack{\text{IId of } h \ \& \ \alpha \\ \triangleq w_i^m}} \cdot \exp[-y_i \alpha h(x_i)]
$$

Note $w_i^m$ is recursive.

i.e, $w_i^{m+1} = \exp[-y_i H_m(x_i)]$
$$
= \exp[-y_i (H_{m-1}(x) + \alpha_m h_m(x))]
$$
$$
= \exp[-y_i H_{m-1}(x)] \cdot \exp[-\alpha_m y_i h_m(x)]
$$
$$
w_i^{m+1} = w_i^m \cdot \exp[-\alpha_m y_i h_m(x)]
$$
