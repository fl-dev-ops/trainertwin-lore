---
title: "Deep Generative Models (GenAI, IITM) class notes — page 63"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 63
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\therefore \nabla_{\phi} D_{KL} \left[ q_{\phi}(z|x) \| p_{\theta}(z) \right]$

$\nabla_{\phi} \left[ -\frac{1}{2} \log |\Sigma_{\phi}(x)| - K + tr[\Sigma_{\phi}(x)] + \|\mu_{\phi}(x)\|_2^2 \right] = \nabla_{\phi}(KL)$

[Diagram: Flow of data and gradients for training a Variational Autoencoder, showing an encoder $q_{\phi}$, a decoder $p_{\theta}$, the reparameterization trick, and the backpropagation of reconstruction and KL divergence losses to update the encoder parameters $\phi$.]

*Associated text and equations from the diagram:*

*Encoder side (left):*
$x_i \rightarrow q_{\phi}(z|x)$
$\rightarrow \mu_{\phi}(x_i)$
$\rightarrow \Sigma_{\phi}(x_i)$
$\nabla_{\phi}() +$
$\nabla_{\phi}(KL)$

*Sampling step (middle):*
$\epsilon_1 \dots \epsilon_M \sim \mathcal{N}(0, I)$
$z_j = \mu_{\phi}(x_i) + \Sigma_{\phi}(x_i) \epsilon_j, \quad j=1 \dots M$
$\nabla_{\phi}$

*Decoder side (right):*
$\theta$ is const.
$p_{\theta}(x|z) \rightarrow \hat{x}_{\theta}(z_j)$
$\frac{1}{M} \sum \|x_i - \hat{x}_{\theta}(z_j)\|_2^2$
$\nabla_{\phi} \frac{1}{M} \sum \|x_i - \hat{x}_{\theta}(z_j)\|_2^2$

$\phi^{t+1} \leftarrow \phi^t + \alpha \nabla_{\phi} J_{\theta}(q_{\phi}):$
one training step for the Encoder.
