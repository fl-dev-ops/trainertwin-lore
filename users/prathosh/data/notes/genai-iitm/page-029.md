---
title: "Deep Generative Models (GenAI, IITM) class notes — page 29"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 29
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

It can be shown that a perfect discriminator (Dw with 100% accuracy) can be learned when the supports of $P_x$ & $P_\theta$ are not alligned
=> The GAN training saturates.

$D_f(P_x || P_\theta)$ will be independent of the generator parameters $\theta$.

**Solution**: use a 'softer' divergence metric, that does not saturate when the manifolds of the supports of $P_x$ & $P_\theta$, do not align.

***

**Wasserstein's Metric (Optimal Transport)**

Given two distributions $P_x$ & $P_{\hat{x}}$,

$$
W(p_x || p_{\hat{x}}) = \min_{d \in \pi(x, \hat{x})} \left[ \mathbb{E}_{x, \hat{x} \sim d} \|x - \hat{x}\|_2 \right]
$$

d: a joint distribution between $P_x$ & $P_{\hat{x}}$.
$\pi(x, \hat{x})$: All possible joint distributions such that
$$
\int_x \pi(x, \hat{x}) dx = P_{\hat{x}}
$$
$$
\int_{\hat{x}} \pi(x, \hat{x}) d\hat{x} = P_x.
$$
