---
title: "Deep Generative Models (GenAI, IITM) class notes — page 80"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 80
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\therefore J_\theta(q) = \underset{q}{\mathbb{E}} \log \frac{P_\theta(x_{0:T})}{q(x_{1:T}|x_0)}
$$
$$
= \underset{q}{\mathbb{E}} \log \left[ \frac{p(x_T) \cdot \prod_{t=1}^T p_\theta(x_{t-1}|x_t)}{\prod_{t=1}^T q(x_t|x_{t-1})} \right]
$$

consider
$$
\log \left[ \frac{p(x_T) \cdot \prod_{t=1}^T p_\theta(x_{t-1}|x_t)}{\prod_{t=1}^T q(x_t|x_{t-1})} \right]
$$
$$
= \log \frac{p(x_T) p_\theta(x_0|x_1) \prod_{t=2}^T p_\theta(x_{t-1}|x_t)}{q(x_1|x_0) \prod_{t=2}^T q(x_t|x_{t-1})}
$$
$$
= \log \frac{p(x_T) p_\theta(x_0|x_1)}{q(x_1|x_0)} + \log \prod_{t=2}^T \frac{p_\theta(x_{t-1}|x_t)}{q(x_t|x_{t-1})}
$$
