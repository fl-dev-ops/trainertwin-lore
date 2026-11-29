---
title: "Mathematical Foundations of ML class notes — page 111"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 111
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

i) $s_i = q k_i^T \quad \forall k \in K, i=1...T$

Let $S = \underset{1 \times dv}{q} \underset{dv \times T}{K^T}$, a T-length vector, quantifying the similarities b/w q & all rows of K.

$$ \hat{s} = \frac{S}{\sqrt{d_v}} $$

$$ \alpha = \text{softmax}(\hat{s}) $$

$\alpha$ represents the scaled similarities b/w q & all the elements of K.

Define attention vector $A_q$ for q as
$$ A_q = \sum_{i=1}^T \alpha_i v_i $$

Q: query K: key V: value

$$ \text{Attention}(Q, K, V) = \left[ \text{softmax} \left( \frac{q K^T}{\sqrt{d_v}} \right) \right] V $$

[Diagram: A mapping from X to Z. X has subscript Txd. An arrow labeled "Attention" and "$\phi(x)$" points from X to Z. Z has subscript Txdv.]
