---
title: "Deep Generative Models (GenAI, IITM) class notes — page 104"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 104
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ \nabla \log p(x_t|y) \approx \nabla \log p(x_t) + \lambda \left( \nabla \log p(x_t|y) - \nabla \log p(x_t) \right) $$

**Boxed:** $$ \nabla_{x_t} \log p(x_t|y) = \lambda \nabla_{x_t} \log p(x_t|y) + (1-\lambda) \nabla_{x_t} \log p(x_t) $$

$\lambda$: hyper-parameter

[Diagram: A U-net architecture. Inputs 'y' and 'x_t, t' go into a U-net block labeled with theta. The block shows arrows for 'decrease dim' and 'increase dim'. The output of the U-net goes to a 'Regressor over \nabla_{x_t} \log p(x_t|y)'.]

null label / text
$\downarrow$
$y = \phi$

[Diagram: A second U-net architecture, noted as '(copy of the above)'. Inputs 'y = \phi' and 'x_t, t' go into a U-net block labeled with theta. The block shows arrows for 'decrease dim' and 'increase dim'. The output of the U-net goes to a 'Regressor over \nabla_{x_t} \log p(x_t)'.]

add both the $(\lambda)$Cond. & $(1-\lambda)$uncond. scores before the gradient step.
