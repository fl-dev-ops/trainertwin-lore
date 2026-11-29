---
title: "Deep Generative Models (GenAI, IITM) class notes — page 32"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 32
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\min_{d \in \pi(x, \hat{x})} \mathbb{E}_{d(x, \hat{x})} \|x - \hat{x}\| = W(P_x \| P_{\hat{x}})$
$\pi$: family of joint distributions s.t
$$ \int_{\hat{x}} \pi(x, \hat{x}) d\hat{x} = P_x $$
$$ \int_{x} \pi(x, \hat{x}) dx = P_{\hat{x}} $$

Transport plan leading to the least amount of work.

The closer $P_x$ & $P_{\hat{x}}$ are, the lesser $W(P_x \| P_{\hat{x}})$ will be.

Wasserstein's metric between two distributions $P_x$ & $P_{\hat{x}}$ is given by:

**Boxed:** $W_p(P_x \| P_{\hat{x}}) = \min_{d \in \pi} \mathbb{E}_{d(x, \hat{x})} \|x - \hat{x}\|_p$

$$ \int_{\hat{x}} \pi(x, \hat{x}) d\hat{x} = P_x $$
$$ \int_{x} \pi(x, \hat{x}) dx = P_{\hat{x}} $$

**Fact**: Wasserstein's metric does not saturate unlike f-div. when the supports of $P_x$ & $P_{\theta}$ does not align.
