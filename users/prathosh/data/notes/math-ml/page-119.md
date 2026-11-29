---
title: "Mathematical Foundations of ML class notes — page 119"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 119
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Figure: A diagram of a teacher network $g_{\phi}(.)$ showing an intermediate layer output $z_t$.]
$$z_t = g_{\phi}(.)|_l$$

[Figure: A diagram of a student network $f_{\theta}(.)$ with input x and output y, showing an intermediate layer output $z_s$.]
$$z_s = f_{\theta}(.)|_l$$

Ensure that $dim(z_t) = dim(z_s)$

Regularize the student network s.t
$D_v(P_{z_t} \| P_{z_s})$ is minimized.

**Boxed:**
$$ \hat{R}_{student}(\theta) = \underset{\theta}{argmin} \left[ D(P_{z_t} \| P_{z_s}) + \frac{1}{N} \sum l(f_{\theta}(.), y) \right] $$

---

**Training NNs with Adaptive learning rate**

NNs are trained with ERM, via gradient descent.

Suppose $\hat{R}(\theta)$ is the ER, grad descent
$$ \theta^{t+1} \leftarrow \theta^t - \alpha \nabla_{\theta} \hat{R}(\theta) $$
$\rightarrow$ fixed learning rate
