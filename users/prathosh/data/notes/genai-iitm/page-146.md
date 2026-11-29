---
title: "Deep Generative Models (GenAI, IITM) class notes — page 146"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 146
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\pi_{\theta}^* = \underset{\theta}{argmax} \mathbb{E}_{(x, y_w, y_l)} \left[ \log \sigma \left( \beta \log \frac{\pi_{\theta}(y_w|x)}{\pi_{ref}(y_w|x)} - \beta \log \frac{\pi_{\theta}(y_l|x)}{\pi_{ref}(y_l|x)} \right) \right]
$$

↳ objective fn for DPO.

The above expression is independent of the reward fn $r_{\phi}()$.

--- End of RLHF ---
