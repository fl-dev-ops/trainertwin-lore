---
title: "Deep Generative Models (GenAI, IITM) class notes — page 109"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 109
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Defining the Decoder or the Reverse process**

$$
P_\theta(x_{t-1}|x_t) = \begin{cases} N(\mu_\theta(x_1), \sigma^2 I) & t=1 \\ q_\sigma(x_{t-1}|x_t, \mu_\theta(x_t)) & \text{otherwise.} \end{cases}
$$

where $\mu_\theta(x_t) = \frac{x_t - \sqrt{1-\alpha_t} \cdot \hat{\epsilon}_\theta}{\sqrt{\alpha_t}}$ : approx for $x_0$

Recall, $x_t = \sqrt{\alpha_t} \cdot x_0 + \sqrt{1-\alpha_t} \cdot \epsilon_t$ , $\epsilon_t \sim N(0,I)$
$x_0 = \frac{(x_t - \sqrt{1-\alpha_t} \cdot \epsilon_t)}{\sqrt{\alpha_t}}$

**The main result:** The ELBO corresponding to the above non-markovian family of models & that of DDPM are the same (off-by a const.)

$\Rightarrow$ **Boxed:** Training the regression network in DDPM is implicitly training all the above non-Markovian Models.

There is no difference b/w training DDPM & DDIMs, but the inference process is different.
