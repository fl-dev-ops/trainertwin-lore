---
title: "Mathematical Foundations of ML class notes — page 120"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 120
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Stochastic gradient descent**
$$
\hat{R}(\theta) = \frac{1}{B} \sum_B l(h_\theta(x), y)
$$
where $B \subset D$, randomly sampled.

**Adaptive learning rate for grad. des**
1) SGD with Momentum
Define $m_t = \beta_1 m_{t-1} + (1-\beta_1) g_t$
where $g_t = \nabla_\theta \hat{R}(\theta)$
$$
\theta^{t+1} \leftarrow \theta_t - \alpha m_t
$$

2) RMSprop:
$$
v_t = \beta_2 v_{t-1} + (1-\beta_2) g_t^2
$$
$$
\theta^{t+1} \leftarrow \theta_t - \frac{\alpha}{\sqrt{v_t}} \odot g_t
$$
