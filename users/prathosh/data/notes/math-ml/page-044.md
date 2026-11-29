---
title: "Mathematical Foundations of ML class notes — page 44"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 44
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Compute
$$q^{t+1}(z) = P_{\theta^t}(z|x)$$
$$= \frac{P_{\theta^t}(x|z) \cdot P_{\theta^t}(z)}{\sum_j P_{\theta^t}(x|z) P_{\theta^t}(z)}$$
$$= \frac{N(x; \mu_j^t, \Sigma_j^t) \cdot \alpha_j^t}{\sum_j (\quad)}$$
$$= \frac{}{\text{denom}}$$

Compute $F_{\theta}(q^{t+1})$
$$= \mathbb{E}_{q^{t+1}} \log \frac{P_{\theta}(x,z)}{q^{t+1}}$$
$$= \mathbb{E}_{P_{\theta^t}(z|x)} \log \frac{P_{\theta}(x,z)}{P_{\theta^t}(z|x)}$$
