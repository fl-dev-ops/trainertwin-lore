---
title: "Deep Generative Models (GenAI, IITM) class notes — page 50"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 50
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

For $t=1$ to $T$:

$$ q_{t+1}^* = \underset{q}{\operatorname{argmax}} J_{\theta^t}(q), \text{ with } \theta^t \text{ a const.} $$

$$ \hat{\theta}_{t+1} = \underset{\theta}{\operatorname{argmax}} J_{\theta}(q_{t+1}), \text{ with } q_{t+1} \text{ a const.} $$

Expectation Maximization (EM) algorithm

Can be shown that EM ensures that
$$ l(\theta_{t+1}) \ge l(\theta_t) $$

**EM for GMM:**

$$ q_{t+1}^* = \underset{q}{\operatorname{argmax}} J_{\theta}(q) $$
$$ = p_{\theta}(z|x) $$
} It can be analytically shown that best $q^*(z|x)$ that optimizes ELBO is $p_{\theta}(z|x)$.

$$ q_{t+1}^* = p_{\theta_t}(z|x) = \frac{p_{\theta_t}(x|z) \cdot p_{\theta_t}(z)}{p_{\theta_t}(x) = \sum_z p_{\theta_t}(x|z) p_{\theta_t}(z)} \quad : \text{Baye's law} $$
