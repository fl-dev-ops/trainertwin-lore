---
title: "Mathematical Foundations of ML class notes — page 29"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 29
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

parameters $\theta = \{p_1, p_2, \dots, p_m\}$

To express the mass function for this RV, we need one-hot representation.

**One hot representation**

For each $v_i$, define an auxillary RV $z_i$ as follows:
$$z_i = \begin{bmatrix} z_i^1 & z_i^2 & \dots & z_i^m \end{bmatrix}, z_i \in \{0, 1\}$$
$$z_i^j = \begin{cases} 1 & \text{pr } j: v_i = a_j \\ 0 & \text{otherwise} \end{cases}$$

Eg $D = \{2, 3, 4, 1, 6 \dots\}$
$$v_i \in \{1, 2, 3, 4, 5, 6\}$$
$$z_1 = \begin{bmatrix} 0 & 1 & 0 & 0 & 0 & 0 \end{bmatrix}$$
$$z_2 = \begin{bmatrix} 0 & 0 & 1 & 0 & 0 & 0 \end{bmatrix}$$

New data $D = \{z_1, z_2, \dots, z_N\}$
$$z_i \in \{0, 1\}^M$$
