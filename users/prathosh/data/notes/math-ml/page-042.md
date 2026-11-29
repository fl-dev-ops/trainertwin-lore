---
title: "Mathematical Foundations of ML class notes — page 42"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 42
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Convergence of the EM algorithm.

Claim: With EM, $l(\theta^{t+1}) \ge l(\theta^t)$

proof: consider $\theta^t$
$$q^{t+1}(z) = P_{\theta^t}(z|x)$$

$$l(\theta^t) = F_{\theta}(q^{t+1})$$

in M step, $\theta^{t+1} = \underset{\theta}{\operatorname{argmax}} \ F_{\theta}(q^{t+1})$

$$ \therefore F_{\theta}(q^{t+1})|_{\theta=\theta^{t+1}} > F_{\theta}(q^{t+1})|_{\theta=\theta^t} $$

also $F_{\theta}(q^{t+1})|_{\theta=\theta^{t+1}} \le l(\theta^{t+1})$,
by Jensen's inequality.

$$ \Rightarrow l(\theta^{t+1}) \ge l(\theta^t) $$
