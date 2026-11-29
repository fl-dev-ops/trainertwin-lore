---
title: "Deep Generative Models (GenAI, IITM) class notes — page 82"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 82
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \log \frac{p(x_T) p_\theta(x_0|x_1)}{q(x_1|x_0)} + \log \prod_{t=2}^T \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)} +$

$(\log \prod_{t=2}^T \frac{q(x_{t-1}|x_0)}{q(x_t|x_0)} = \log \frac{q(x_1|x_0) q(x_2|x_0)...}{q(x_2|x_0) q(x_3|x_0)...})$

$= \log \frac{p(x_T) p_\theta(x_0|x_1)}{q(x_1|x_0)} + \log \prod_{t=2}^T \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)} + \log \frac{q(x_1|x_0)}{q(x_T|x_0)}$

$= \log p_\theta(x_0|x_1) + \log \frac{p(x_T)}{q(x_T|x_0)} + \log \prod_{t=2}^T \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)}$

$= \log p_\theta(x_0|x_1) + \log \frac{p(x_T)}{q(x_T|x_0)} + \sum_{t=2}^T \log \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)}$

Bringing in the outer expectation term,
