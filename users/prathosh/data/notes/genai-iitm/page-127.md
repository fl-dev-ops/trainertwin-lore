---
title: "Deep Generative Models (GenAI, IITM) class notes — page 127"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 127
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Let $V_K \subset V$ be the top-K tokens:
$$V_K = \{v_1, v_2, ..., v_K\} \text{ where}$$
$$p(v_1) \ge p(v_2) \ge ... \ge p(v_K)$$

$$P_K(v_i) = \frac{p(v_i)}{\sum_{j=1}^K p(v_j)} \text{ for } v_i \in V_K$$

then $\hat{y}_t^* \sim \text{Categorical}(P_K)$

d) **Top-p sampling / Nucleus sampling**
Sample from the smallest subset of tokens whose total probability mass exceeds $p \in [0,1]$

e) Temperature scaling
$$z_t' = \frac{z_t}{T} \quad, \quad T: \text{temperature}$$
$$\hat{y}_t = \text{softmax}(z_t')$$

$T < 1$: sharper dist. , $T > 1$: Flatter
***
End of AR Models
***
