---
title: "Deep Generative Models (GenAI, IITM) class notes — page 159"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 159
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$p_t(\cdot|z) = \mathcal{N}(x; \alpha_t z, \beta_t^2 I)$$
$$p_0(\cdot|z) = \mathcal{N}(0, I)$$
$$p_1(\cdot|z) = \mathcal{N}(\alpha_1 z, \beta_1^2 I) = \delta_z$$

Sampling from marginal,
$z \sim p_{data}, \epsilon \sim p_{init} = \mathcal{N}(0, I)$
$x = \alpha_t z + \beta_t \epsilon \sim p_t$

---

**Conditional & Marginal Vector Fields**

Conditional vector field:
$u_t^{tar}(\cdot|z)$ vector field s.t the ODE defined by it, yields $p_t(\cdot|z)$
$x_0 \sim p_{init}, \frac{d}{dt} X_t = u_t^{tar}(X_t|z)$
$\Rightarrow X_t \sim p_t(\cdot|z) \quad 0 \le t \le 1.$
