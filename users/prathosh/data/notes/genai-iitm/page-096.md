---
title: "Deep Generative Models (GenAI, IITM) class notes — page 96"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 96
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Inference in a DDPM** :

start with $x_T \sim N(0, I)$

for $t=T, T-1 \dots, 1$
do:
get $\hat{x}_{\theta^*}(x_t)$ from the NN

[Diagram: A U-net with parameters $\theta^*$ takes $x_t, t$ as input, decreases and then increases dimension, and outputs $\hat{x}_{\theta^*}(x_t)$. This is described as a forward pass.]

$x_{t-1} = \mu_{\theta^*}(x_t) + \sigma_q^2 \epsilon$ , $\epsilon \sim N(0, I)$
$\hookrightarrow$ sampling from $p_{\theta}(x_{t-1}|x_t)$

$$\mu_{\theta^*}(x_t) = \frac{(1-\bar{\alpha}_{t-1}).\sqrt{\alpha_t}}{1-\bar{\alpha}_t} x_t + \frac{(1-\alpha_t).\sqrt{\bar{\alpha}_{t-1}}}{1-\bar{\alpha}_t} . \hat{x}_{\theta^*}(x_t)$$

return $x_0$ : A new generated sample.

To sample in a DDPM, we need to perform T number of forward passes through the trained NN ($\theta^*$).

---
End of DDPM training & Inference
---
