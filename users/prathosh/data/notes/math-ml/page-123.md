---
title: "Mathematical Foundations of ML class notes — page 123"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 123
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Let $I(R)$ be the impurity function.

$$L(j,t) = \frac{N_L}{N_m} I(R_L) + \frac{N_r}{N_m} I(R_r)$$

where $N_L, N_r$ are number of samples that traverse the left & Right regions $R_L$ & $R_r$, respectively.

***

**Example Impurity functions**

i) Entropy or Information gain.

suppose $p_k$ is the proportion of training samples from Class-K in region $R_m$.

Entropy of a Node
$$H(R_m) = - \sum_{k=1}^{K} p_k \log_2(p_k)$$

$$\hat{I}(j,t) = H(R_{parent}) - \left[ \frac{N_L}{N_m} H(R_L) + H(R_r) \frac{N_r}{N_m} \right]$$

choose a split that minimize $-\hat{I}(j,t)$.
