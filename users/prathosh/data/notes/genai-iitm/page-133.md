---
title: "Deep Generative Models (GenAI, IITM) class notes — page 133"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 133
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Define the value function as follows:
$$ V^{\pi}(s_t) = \mathbb{E}_{\pi} \left[ \sum_{k=0}^{\infty} \gamma^k r(s_k, a_k) \mid s_0 = s_t \right] $$

q-function:
$$ q^{\pi}(s_t, a_t) = \mathbb{E}_{\pi} \left[ \sum_{k=0}^{\infty} \gamma^k r(s_k, a_k) \mid s_0 = s_t, a_0 = a_t \right] $$

Advantage function:
$$ A^{\pi}(s, a) = q^{\pi}(s, a) - V^{\pi}(s) $$

We need to compute:
$$ R_t - V^{\pi}(s_t) $$

**claim**: $R_t - V^{\pi}(s_t)$ is an unbiased estimator of the advantage function.

consider $\mathbb{E} \left[ R_t - V^{\pi}(s_t) \mid s_t, a_t \right]$
$$ = \mathbb{E} \left[ R_t \mid s_t, a_t \right] - V^{\pi}(s_t) $$
$$ = q^{\pi}(s_t, a_t) - V^{\pi}(s_t) = A^{\pi}(s_t, a_t) $$
