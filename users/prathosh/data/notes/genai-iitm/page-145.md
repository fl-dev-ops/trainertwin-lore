---
title: "Deep Generative Models (GenAI, IITM) class notes — page 145"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 145
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$log \pi^*(y|x) = \log \pi_{ref}(y|x) - \log(z(x)) + \frac{1}{\beta} r_{\phi}(x,y)$

rearranging the terms,

**Boxed:** $$ r_{\phi}^*(x,y) = \beta \log \frac{\pi^*(y|x)}{\pi_{ref}(y|x)} + \beta \log z(x) $$

If $r_{\phi}^*$ is substituted in the Bradley-Terry model, we get the following:

$$ p(y_w > y_l) = \frac{e^{r_{\phi}(x, y_w)}}{e^{r_{\phi}(x, y_w)} + e^{r_{\phi}(x, y_l)}} \quad - (1) $$

substituting $r^*$ in eq-(1),

$$ p(y_w > y_l) = \sigma \left( \beta \log \frac{\pi_{\theta}(y_w|x)}{\pi_{ref}(y_w|x)} - \beta \log \frac{\pi_{\theta}(y_l|x)}{\pi_{ref}(y_l|x)} \right) $$

$$ \pi_{\theta} = \underset{\pi}{\operatorname{argmax}} \left[ \log p(y_w > y_l) \right] $$
