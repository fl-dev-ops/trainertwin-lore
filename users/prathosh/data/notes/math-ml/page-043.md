---
title: "Mathematical Foundations of ML class notes — page 43"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 43
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**EM algorithm for GMMs.**

$P_\theta(x) = \sum_z P_\theta(x, z)$

$= \sum_j \alpha_j N(x; \mu_j, \Sigma_j)$

$= \sum_z P_\theta(z) \cdot P_\theta(x|z)$

$z \sim \text{Discrete} \{\alpha_1, \alpha_2 \dots \alpha_M\}$, $P_\theta(z) = \alpha_j$

$P_\theta(x|z=j) \sim N(x; \mu_j, \Sigma_j)$

$\theta = \left\{ \alpha_1, \alpha_2, \dots, \alpha_M, \mu_1, \mu_2, \dots, \mu_M, \Sigma_1, \Sigma_2, \dots, \Sigma_M \right\}$

$0 \le \alpha \le 1$, $\mu \in \mathbb{R}^d$, $\Sigma \in \mathbb{R}^{d \times d}$

**EM for GMM:**

initialize $\theta^t$
