---
title: "Deep Generative Models (GenAI, IITM) class notes — page 139"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 139
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Can be verified that,
$\nabla_{\theta} L(\theta) = \nabla_{\theta} J(\theta)$ at $\theta = \theta_{old}$.

In methods such as ppo, the surrogate objective is used.

**Boxed:**
$$
L_{IS}(\theta) = \underset{\pi_{\theta_{old}}}{\mathbb{E}} \left[ \frac{\pi_{\theta}(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} \cdot A_t \right]
$$

In the above formulation, if $\pi_{\theta}$ deviates 'too much' from $\pi_{\theta_{old}}$, the objective function explodes & leads to high variance estimates (instability)

To avoid the above problem, the objective function is constrained to restrict $\pi_{\theta}$ deviating too much from $\pi_{\theta_{old}}$, via a distributional divergence.

---

**Trust Region policy Optimization (TRPO).**
