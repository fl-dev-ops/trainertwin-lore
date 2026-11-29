---
title: "Deep Generative Models (GenAI, IITM) class notes — page 122"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 122
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\hat{z}_j$ (output of FCL) is projected on to the space of vocab. via a linear projection, $W_p$.

$\hat{y}_j = \text{softmax}(\tilde{z}_j)$ : output of the transformer.

---

**Skip-Connections & Normalization**

[Diagram: A residual or skip connection where the input x is added to the output of a function block f(x) to produce y = x + f(x)]

Skip | Residual Connection

**Layer-Normalization** :

Given $x \in \mathbb{R}^{d_m}$,

$\mu = \frac{1}{d_m} \sum_{k=1}^{d_m} x_k \quad \sigma^2 = \frac{1}{d_m} \sum_{k=1}^{d_m} (x_k - \mu)^2$

$$
\text{layernorm}(x) = \gamma \cdot \left[ \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \right] + \beta
$$
$\epsilon = 0.01$

$\gamma$ & $\beta$ are learnable parameters
