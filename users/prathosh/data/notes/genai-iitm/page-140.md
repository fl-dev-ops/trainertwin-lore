---
title: "Deep Generative Models (GenAI, IITM) class notes — page 140"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 140
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
L_{TRPO}(\theta) = \underset{\pi_{\theta_{old}}}{\mathbb{E}} \left[ r_t . A_t \right]
$$
s.t $D_{KL} \left( \pi_{\theta_{old}}(\cdot|s) || \pi_{\theta}(\cdot|s) \right) \le \delta$

where $\delta$ is a hyperparameter.

---

solving the above constrained optimization problem is non-trivial. & thus, PPO proposes a surrogate objective that does not compute the KL-divergence explicitly.

**Proximal policy optimization**

Let $r_t(\theta) = \frac{\pi_{\theta}(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)}$

$$
L_{PPO}(\theta) = \underset{\pi_{\theta_{old}}}{\mathbb{E}} \left[ \min \left( r_t . A_t, \text{clip}(r_t, 1-\epsilon, 1+\epsilon).A_t \right) \right]
$$

where $A_t$: estimate of the advantage function
$\epsilon$: a small constant (0.1, 0.2).
