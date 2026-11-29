---
title: "Deep Generative Models (GenAI, IITM) class notes — page 161"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 161
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Continuity Equation: Thm**

Consider a flow model with field $u_t^{tar}$ with $x_0 \sim P_{init} = P_0$. Then $x_t \sim P_t \forall t$
if f
$$
\partial_t P_t(x) = -\text{div}(P_t \cdot u_t)(x)
$$
$$
\forall x \in \mathbb{R}^d, 0 \le t \le 1
$$

where $\partial_t P_t(x) = \frac{d}{dt} p(t)$

& $\text{div}(V_t) = \sum_{i=1}^d \frac{\partial}{\partial x_i} v_t^i(x)$.

**proof:**

Consider
$$
\partial_t P_t(x) = \partial_t \int P_t(x|z) \cdot P_{data}(z) dz
$$
$$
= \int \partial_t \left( P_t(x|z) \cdot P_{data}(z) \right) dz
$$
$$
= \int - \text{div} \left( P_t(\cdot|z) \cdot u_t^{tar}(x|z) \right) P_{data}(z) dz
$$
