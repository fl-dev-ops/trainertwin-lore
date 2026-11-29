---
title: "Mathematical Foundations of ML class notes — page 112"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 112
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Multi-head Attention**

Learn multiple attention projections on $X$, call them $Z_1, Z_2 \dots Z_M$

where $Z_j : Attn(X)$

Define
$$ \underset{T \times d_v}{MHA(X)} = \underset{T \times (m \times d_v)}{[Z_1 Z_2 \dots Z_M]} W_z. $$

---

$h_\theta(x) : X \to Y$

regularize($\theta$)

$h_\theta(x) = W_2 \sigma(W_1 x) \quad \theta = \{W_1, W_2\}$
$= W_2 z$
$\qquad z = \sigma(W_1 x)$

$h_\theta(x)$ can be viewed as a fn. of $\theta$ & $z$
