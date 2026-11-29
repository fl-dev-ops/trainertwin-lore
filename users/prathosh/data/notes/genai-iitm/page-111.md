---
title: "Deep Generative Models (GenAI, IITM) class notes — page 111"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 111
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

when $\sigma_t = \frac{\sqrt{(1-\alpha_{t-1})}}{\sqrt{1-\alpha_t}} \cdot \frac{\sqrt{1-\alpha_t}}{\sqrt{\alpha_{t-1}}}$,

the above random process reduces to DDPM.

when $\sigma_t = 0$, the sampling process has the following form:

**Boxed:**
$$ x_{t-1} = \sqrt{\alpha_{t-1}} \left[ \frac{x_t - \sqrt{1-\alpha_t} \cdot \hat{\epsilon}_{\theta^*}}{\sqrt{\alpha_t}} \right] + \sqrt{1-\alpha_{t-1}} \cdot \hat{\epsilon}_{\theta^*} $$

The above sampling process is deterministic.

The only randomness is from $x_T \sim N(0, I)$

with $\sigma_t=0$, the above model is called DDIM.

$\Rightarrow$ the forward process in DDIM with $\sigma_t=0$, is also deterministic.

The above implies that DDIM has a unique invertibility. (DDIM Inversion).

--- End of Diffusion Models ---
