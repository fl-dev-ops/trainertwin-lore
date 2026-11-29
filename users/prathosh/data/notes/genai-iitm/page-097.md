---
title: "Deep Generative Models (GenAI, IITM) class notes — page 97"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 97
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Alternate Interpretations of DDPM**

a) DDPM as regression over added "noise".

Recall, the forward process of DDPM,
$$x_t = \sqrt{\bar{\alpha}_t} \cdot x_0 + \sqrt{1-\bar{\alpha}_t} \cdot \epsilon_t \quad \epsilon_t \sim N(0, I)$$

Rearranging the above terms,
$$x_0 = \frac{x_t - \sqrt{1-\bar{\alpha}_t} \cdot \epsilon_t}{\sqrt{\bar{\alpha}_t}} \quad - (1)$$

$\epsilon_t$: noise added to $x_0$, to convert it into $x_t$.

Consistency term in the ELBO: $|| \mu_\theta - \mu_q ||_2^2$

$\mu_q$: mean of $q(x_{t-1}|x_t, x_0)$
$\mu_\theta$: mean of $p_\theta(x_{t-1}|x_t)$

Represent $\mu_q$, in terms of $x_t$ & $\epsilon_t$.
$$\mu_q(x_t, x_0) = \frac{\sqrt{\alpha_t} \cdot (1-\bar{\alpha}_{t-1}) \cdot x_t + \sqrt{\bar{\alpha}_{t-1}} \cdot (1-\alpha_t) \cdot x_0}{1-\bar{\alpha}_t}$$

Replacing $x_0$, above using Eq. 1.
