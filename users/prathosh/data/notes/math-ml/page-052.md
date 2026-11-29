---
title: "Mathematical Foundations of ML class notes — page 52"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 52
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

To count $K$, define a window fn
$$
\phi(u) = \begin{cases} 1 & \text{if } |u_j| \le 1/2 \quad j=1 \dots d \\ 0 & \text{otherwise} \end{cases}
$$

$$
\phi\left(\frac{x-x_i}{h}\right)
$$
: Indicates whether $x_i$ is within the hyper-cube of volume $h^d$ centered around $x$

$$
P_x(x) = \frac{K}{nV}
$$

$$
P_x(x) = \frac{\sum_{i=1}^n \phi\left(\frac{x-x_i}{h}\right)}{n \cdot h^d}
$$

$\phi(u)$ can be made smoother by choosing $\phi(u) = \exp\left(-||u-u_0||_2^2\right)$
