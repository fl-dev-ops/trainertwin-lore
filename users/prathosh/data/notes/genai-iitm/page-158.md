---
title: "Deep Generative Models (GenAI, IITM) class notes — page 158"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 158
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

set of distributions $P_t(x|z)$ over $\mathbb{R}^d$
s.t
$$P_0(\cdot|z) = P_{init} \quad, \quad P_1(\cdot|z) = \delta_z \quad \forall z.$$

Every conditional probability path $P_t(x|z)$ induces a marginal probability path $P_t(x)$
$P_t(x)$ is obtained by
$\hat{z} \sim P_{data}$ & sample $\hat{x} \sim P_t(\cdot|z=\hat{z})$

$$P_t(x) = \int P_t(x|z) \cdot P_{data}(z) dz$$
; Marginal path.

H.W: show that $P_t(x) = P_{init}$ at $t=0$
$= P_{data}$ at $t=1$.

**Example of a probability path.** :
Gaussian Conditional path :

Let $\alpha_t, \beta_t$ be two cont. diff. monotonic functions, s.t $\alpha_0 = \beta_1 = 0$ & $\alpha_1 = \beta_0 = 1$
