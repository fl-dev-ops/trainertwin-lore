---
title: "Deep Generative Models (GenAI, IITM) class notes — page 115"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 115
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$s_i = q^T K_i$ : similarity b/w q & $K_i$
(scalar).

$s_{1 \times T} = q^T_{1 \times dv} K^T_{dv \times T}$ : similarities b/w the given query & all the keys.

**Step 2** : scaling the dot-product to normalize

$$ \hat{s} = \frac{q^T K^T}{\sqrt{d_v}} $$

**Step 3** : Convert elements of $\hat{s}$ to have values between 0 & 1, & sum to 1.

$$ \alpha = \text{softmax}(\hat{s}) $$

$\text{softmax}(\hat{s}) ; \mathbb{R}^T \to \mathbb{R}^{[0,1]}$

$$ \alpha_i = \frac{\exp\left(\frac{q^T K_i}{\sqrt{d_v}}\right)}{\sum_{j=1}^T \exp\left(\frac{q^T K_j}{\sqrt{d_v}}\right)} $$

$0 \le \alpha_i \le 1$ , $\sum_{j=1}^T \alpha_i = 1$.

$\alpha_s$ represent the scaled similarities between the
