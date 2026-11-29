---
title: "Deep Generative Models (GenAI, IITM) class notes — page 166"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 166
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\alpha_t = t$, $\beta_t = 1-t$ , $\dot{\alpha}_t = 1$ $\dot{\beta}_t = -1$

**Boxed:**
$$= || u_t^\theta(tz + (1-t)\epsilon) - (z-\epsilon) ||^2$$

**Inference:**
start from $x_0 \sim p_{init}$ ($N(0, I)$)

&

$x_{t+h} = x_t + h u_t^\theta(x_t)$

---
Flow Matching
---
