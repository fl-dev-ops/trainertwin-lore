---
title: "Mathematical Foundations of ML class notes — page 106"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 106
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

consider the norm of the derivative,
$$||\frac{\partial h_T}{\partial h_t}|| \le \prod_{k=t}^{T-1} \left( ||diag(\sigma'(z_{k+1}))|| \cdot ||W_1|| \right)$$

$$||diag(\sigma'(z_{k+1}))|| \le 1$$

Let $d_{max}$ be the largest singular value of $W_1$. , $||W_1|| = d_{max}$

**Boxed:**
$$
\Rightarrow ||\frac{\partial h_T}{\partial h_t}|| \le (d_{max})^{T-t}
$$

as the gap T-t increases, $(d_{max})^{T-t}$ decays exponentially.

---

**The General Mathematical objective.**

In a recurrent system,
$$h_t = \mathcal{F}(h_{t-1}, x_t)$$
