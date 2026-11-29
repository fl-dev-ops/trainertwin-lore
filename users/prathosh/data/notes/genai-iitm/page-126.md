---
title: "Deep Generative Models (GenAI, IITM) class notes — page 126"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 126
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

the transformer at the t$^{th}$ token, corresponding to the position of $x_t$ in the vocab. V.

$\hat{y}_t = \text{softmax}(\tilde{z}_t) \quad, \quad \sum_{i=1}^V \hat{y}_{t,i} = 1$

$\therefore \hat{y}_{t,i} = \text{prob}\left(x_t = v_i \mid x_{<t}\right)$

---

**Inference in an AR Model**

a) Greedy Decoding

$$ \hat{y}_t^* = \underset{v \in V}{\text{argmax}} P_{\theta}(x_t=v | x_{<t}) $$

b) sampling:

$$ \hat{y}_t^* \sim \text{Categorical}(\hat{y}_t) $$

c) Top-k sampling
