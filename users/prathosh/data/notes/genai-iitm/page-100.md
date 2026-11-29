---
title: "Deep Generative Models (GenAI, IITM) class notes — page 100"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 100
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Expressing the consistency term in terms of score-functions.

$$
\mu_q(x_t, x_0) = \frac{\sqrt{\alpha_t} \cdot (1-\bar{\alpha}_{t-1}) \cdot x_t + \sqrt{\bar{\alpha}_{t-1}} \cdot (1-\alpha_t) \cdot \overbrace{x_0}^{\frac{x_t + (1-\bar{\alpha}_t) \cdot \nabla_{x_t} \log p(x_t)}{\sqrt{\bar{\alpha}_t}}}}{1-\bar{\alpha}_t}
$$

**Boxed:**
$$
\mu_q = \frac{1}{\sqrt{\alpha_t}} \cdot x_t + \frac{1-\alpha_t}{\sqrt{\alpha_t}} \cdot \nabla_{x_t} \log p(x_t)
$$

$$
\mu_\theta = \frac{1}{\sqrt{\alpha_t}} \cdot x_t + \frac{1-\alpha_t}{\sqrt{\alpha_t}} \cdot S_\theta(x_t)
$$

$S_\theta(x_t)$ : predicted score using NN.

Consistency term $\propto ||\mu_q - \mu_\theta||_2^2$

$$
\propto ||\nabla_{x_t} \log p(x_t) - S_\theta(x_t)||_2^2
$$

**Regression over the score function.**

[Diagram: A U-net block diagram representing a regressor. Input $x_t, t$ goes into a U-net parameterized by $\theta$, which first decreases dimension and then increases dimension. The output is $S_\theta(x_t)$. This output is used to compute the loss $||\nabla_{x_t} \log p(x_t) - S_\theta(x_t)||_2^2$. The entire process is described as regression on the score function.]
