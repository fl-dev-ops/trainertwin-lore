---
title: "Deep Generative Models (GenAI, IITM) class notes — page 143"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 143
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**The Bradley-Terry Reward Models**

Models the likelihood of $y_w > y_l$.

Mathematically,
$$p(y_w > y_l) = \frac{e^{r_\phi(x, y_w)}}{e^{r_\phi(x, y_w)} + e^{r_\phi(x, y_l)}}$$
$$= \sigma(r_\phi(x, y_w) - r_\phi(x, y_l))$$
where $\sigma(t) = \frac{1}{1+e^{-t}}$

we seek that $r_\phi$ which maximizes the log-likelihood of $p(y_w > y_l)$

**Boxed:**
$$L_{reward} = \underset{(x, y_w, y_l)}{\mathbb{E}} \left[ \log p(y_w > y_l) \right]$$
$$= \underset{(x, y_w, y_l)}{\mathbb{E}} \left[ \log \sigma(r_\phi(x, y_w) - r_\phi(x, y_l)) \right]$$

$$\phi^* = \underset{\phi}{\text{argmax}} \ L_{reward}(\phi)$$
