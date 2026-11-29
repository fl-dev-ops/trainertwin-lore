---
title: "Deep Generative Models (GenAI, IITM) class notes — page 116"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 116
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

query $q$ & all the keys $K_i$, $i=1...T$.

**Step 4**: Define Attention
$$
\text{Attention}(q, K, V) = \sum_{i=1}^{T} \alpha_i v_i
$$
where $v_i \in V$, value matrix of the given sequence.

Attention for all the query tokens:
$$
Q \in \mathbb{R}^{T \times d_v}
$$
$$
\text{Attention}(Q, K, V) = \left[ \text{softmax}\left(\frac{QK^T}{\sqrt{d_v}}\right) \right] V
$$
