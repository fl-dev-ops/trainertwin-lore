---
title: "Deep Generative Models (GenAI, IITM) class notes — page 60"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 60
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

with the above,
$$ \log P_{\theta}(x|z) = \log \left( \frac{1}{(2\pi)^{d/2}} \exp^{-\left[ ||x - \hat{x}_{\theta}(z)||_2^2 \right]} \right) $$
$$ \propto - ||x - \hat{x}_{\theta}(z)||_2^2 $$
$$ \Rightarrow $$
$$ \nabla_{\phi} \underset{q_{\phi}(z|x)}{\mathbb{E}} \log P_{\theta}(x|z) = $$
$$ \nabla_{\phi} \underset{P_{\epsilon}}{\mathbb{E}} \log P_{\theta}(x|g(\epsilon)) = $$
$$ \nabla_{\phi} \left[ -\frac{1}{M} \sum_{j=1}^{M} ||x_i - \hat{x}_{\theta}(z_j)||_2^2 \right] $$
where $z_j = \mu_{\phi}(x_i) + \Sigma_{\phi}(x_i).\epsilon_j$
$\epsilon_1 \dots \epsilon_j \sim N(0, I)$
