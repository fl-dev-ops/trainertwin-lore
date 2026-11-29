---
title: "Mathematical Foundations of ML class notes — page 121"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 121
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

3) Adaptive momentum Estimation (Adam)

$$m_t = \beta_1 m_{t-1} + (1-\beta_1) g_t$$

$$v_t = \beta_2 v_{t-1} + (1-\beta_2) g_t^2$$

$$\theta^{t+1} \leftarrow \theta_t - \frac{\alpha}{\sqrt{v_t}} \cdot m_t$$
