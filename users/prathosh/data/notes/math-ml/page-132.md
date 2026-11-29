---
title: "Mathematical Foundations of ML class notes — page 132"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 132
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$LHS = L(y_i, H_{m-1}(x_i)) + \alpha g_i h(x_i)$

$$ \underset{\alpha, h}{\text{argmin}} \sum_{i=1}^{N} \left[ \underbrace{L(y_i, H_{m-1}(x_i))}_{\text{Ild of h&}\alpha} + \alpha g_i h(x_i) \right] $$

**Boxed:**
$$ = \underset{\alpha, h}{\text{argmin}} \sum_{i=1}^{N} \alpha . g_i h(x_i) $$

$g_i |_{H=H_{m-1}}$ can be computed.

question: How to minimize $\sum g_i h(x_i)$

note that $\sum g_i h(x_i) = \langle g, h \rangle$

$\Rightarrow \underset{h}{\text{argmin}} \langle g, h \rangle = h^* | h^* \propto -g_i$

To find $h^*$ that is proportional to $-g_i$: solve a regression problem with $-g_i$ as labels.
$$ h_m = \underset{h}{\text{argmin}} \sum_{i=1}^{N} \left[ -g_i - h(x_i) \right]^2 $$
