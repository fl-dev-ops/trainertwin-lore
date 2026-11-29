---
title: "Deep Generative Models (GenAI, IITM) class notes — page 148"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 148
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

First step in applying SSM to discrete sequences is to discretize the Model.

suppose we have a discrete input sequence given by $u = (u_0, u_1, u_2 \dots)$ which is obtained by discretizing $u(t)$, $u_k = u(k\Delta)$ where $\Delta$ is the step-size.

[Figure: A continuous function u(t) is sampled at discrete time steps with step-size Δ to produce the sequence u_0, u_1, u_2, ...]

**Discrete SSMs via Bilinear Method**

After discretization, the SSM parameters change as:
$$ \bar{A} = \left(I - \frac{\Delta}{2} \cdot A\right)^{-1} \left(I + \frac{\Delta}{2} \cdot A\right) $$
$$ \bar{B} = \left(I - \frac{\Delta}{2} \cdot A\right)^{-1} \Delta B $$
$$ \bar{C} = C $$

here I is the identity matrix & $\Delta$ is the step-size used for discretization.
