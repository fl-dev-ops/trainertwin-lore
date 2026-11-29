---
title: "Deep Generative Models (GenAI, IITM) class notes — page 49"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 49
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$p_{\theta}(x) = \sum_{j=1}^{M} \alpha_j \cdot N(x; \mu_j, \Sigma_j) : GMM$

parameters of a GMM:
$\theta = \{\alpha_1, \alpha_2, ..., \alpha_M, \mu_1, \mu_2, ..., \mu_M, \Sigma_1, \Sigma_2, ..., \Sigma_M\}$

since $x \in \mathbb{R}^d$, $\mu_j \in \mathbb{R}^d$, $\Sigma_j \in \mathbb{R}^{d \times d}$
$0 \le \alpha_j \le 1$, $\sum_{j=1}^{M} \alpha_j = 1$.

**Goal**: Estimate $\theta$, via ELBO optimization.

$\theta^*, q^* = \underset{\theta, q}{\text{argmax}} J_{\theta}(q)$

The above optimization can be solved iteratively by optimizing for $\theta$ & $q$, one after the other.

**Algorithm**:

Let $\theta_t$ & $q_t$, represent the Estimates at iteration $t$.
