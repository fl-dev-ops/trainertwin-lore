---
title: "Mathematical Foundations of ML class notes — page 33"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 33
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Mixture Densities & EM**

A mixture density model:
$$
P_{\theta}(v) = \sum_{j=1}^{M} \alpha_j P_{\theta_j}(v)
$$
where $P_{\theta_j}$ is a density fn.
$0 \le \alpha_j \le 1$ & $\sum_j \alpha_j = 1$

**Gaussian Mixture density**
$$
P_{\theta_j}() = N( ; \mu_j, \Sigma_j)
$$

**Maximum likelihood Est. for Mixture**

Recall,
$$
\theta = \underset{\theta}{\operatorname{argmax}} \sum_{i=1}^{N} \log P_{\theta}(v_i)
$$

In the case of mixture density
$$
\theta = \{ \alpha_j, \mu_j, \Sigma_j \}_{j=1..M}
$$
$$
\sum_{i=1}^{N} \log P_{\theta}(v_i) = \sum_{i=1}^{N} \log \sum_{j=1}^{M} \alpha_j N(v_i; \mu_j, \Sigma_j)
$$
