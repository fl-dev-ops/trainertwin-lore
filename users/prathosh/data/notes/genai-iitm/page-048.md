---
title: "Deep Generative Models (GenAI, IITM) class notes — page 48"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 48
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\theta^* = \arg\max_{\theta, q} J_{\theta}(q)$ : Approximate with ELBO.

The fundamental problem solved in any latent var. generative model is given below.
ELBO maximization, find $\theta$ & $q$ that maximizes the ELBO, $J_{\theta}(q)$.

**Boxed:**
$$
\theta^*, q^* = \arg\max_{\theta, q} \mathbb{E}_{q(z|x)} \log \frac{P_{\theta}(x,z)}{q(z|x)}
$$

---

**Example from Classical ML :**

Gaussian Mixture Model (GMM).

$z$ is discrete $z \in \{1, 2, ..., M\}$

$P_{\theta}(x) = \sum_z P_{\theta}(x,z) = \sum_z P_{\theta}(z) P_{\theta}(x|z)$

$P_{\theta}(x) = \sum_{j=1}^M P_{\theta}(z=j) \cdot P_{\theta}(x|z=j)$

In a GMM, $P_{\theta}(z=j) = \alpha_j$

$P_{\theta}(x|z=j) = \mathcal{N}(x; \mu_j, \Sigma_j) \propto \exp\left(-(x-\mu_j)^T \Sigma_j^{-1} (x-\mu_j)\right)$
