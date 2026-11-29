---
title: "Deep Generative Models (GenAI, IITM) class notes — page 160"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 160
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Thm: Marginalization Theorem.**

Let $u_t^{tar}(x|z)$ be a conditional vector field. Then the marginal vector field defined as $u_t^{tar}(x)$
$$u_t^{tar}(x) = \int u_t^{tar}(x|z) \cdot \frac{P_t(x|z) P_{data}(z)}{P_t(x)} dz$$

follows the marginal probability path. i.e,
$x_0 \sim P_{init}$ , $\frac{d}{dt} X_t = u_t^{tar}(x_t)$
$$\Rightarrow X_t \sim P_t \quad 0 \le t \le 1.$$

In particular, $X_1 \sim P_{data}$.

$u_t^{tar}$ pushes $P_{init}$ to $P_{data}$.
