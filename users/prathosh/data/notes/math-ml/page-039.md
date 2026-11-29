---
title: "Mathematical Foundations of ML class notes — page 39"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 39
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Expectation Maximization Algorithm.**

Recall,
$$F_{\theta}(q) = \mathbb{E}_{q(z)} \log \frac{P_{\theta}(x,z)}{q(z)}$$

The optimal $q(z) = P_{\theta}(z|x)$

suppose we evaluate $F_{\theta}(q)$ at some $\theta^t$

$q(z)$ & $F_{\theta}(q)$ can be evaluated at different values of parameter $\theta$.

---

**EM algorithm:**

Initialize $\theta^1$
For t=1 to convergence do:
$$q^{t+1}(z) = P_{\theta^t}(z|x)$$

Compute $F_{\theta}(q^{t+1}) = \mathbb{E}_{q^{t+1}} \log \frac{P_{\theta}(x,z)}{q^{t+1}}$

E-step
