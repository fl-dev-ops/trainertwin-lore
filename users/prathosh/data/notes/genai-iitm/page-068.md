---
title: "Deep Generative Models (GenAI, IITM) class notes — page 68"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 68
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Posterior-collapse in a naive VAE**

[Figure: A block diagram of a VAE. Input x goes to an encoder q_phi(z|x) which outputs z. z then goes to a decoder p_theta(x|z) which outputs x_hat_theta(z).]

In a VAE, the second term in ELBO,
$$
D_{KL}\left(q_{\phi}(z|x) \parallel p(z)\right) \text{ is minimized}
$$

∀ x, $q_{\phi}(z|x)$ is forcefully made to be the same as $p(z)$ ($N(0, I)$).

The decoder will see it difficult to differentiate b/w two input samples $x_i$ & $x_j$

∴ $q_{\phi}(z|x_i) = q_{\phi}(z|x_j) = N(0, I)$

$z_i \sim q_{\phi}(z|x_i)$ & $z_j \sim q_{\phi}(z|x_j)$

---

**Solution for posterior collapse in VAE**

$$
J_{\theta}(q_{\phi}) = \underbrace{||x - \hat{x}_{\theta}(z)||_2^2}_{\text{reconstruction term on x}} + \underbrace{D_{KL}\left(q_{\phi}(z|x) \parallel p(z)\right)}_{\text{Regularization term on z}}
$$
