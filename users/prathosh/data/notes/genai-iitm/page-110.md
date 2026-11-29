---
title: "Deep Generative Models (GenAI, IITM) class notes — page 110"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 110
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Inference with DDIMs**

Sampling from $P_{\theta}(x_{t-1}|x_t)$

$$
P_{\theta}(x_{t-1}|x_t) = \begin{cases} N(\mu_{\theta}(x_1), \sigma^2 I) & t=1 \\ q_{\sigma}(x_{t-1}|x_t, \mu_{\theta}(x_t)) & \text{otherwise.} \end{cases}
$$

$$
\mu_{\theta}(x_t) = \frac{x_t - \sqrt{1-\alpha_t} \cdot \hat{\epsilon}_{\theta}}{\sqrt{\alpha_t}} \Rightarrow \frac{x_t - \sqrt{\alpha_t} \cdot \mu_{\theta}^*}{\sqrt{1-\alpha_t}} = \hat{\epsilon}_{\theta}
$$

$$
q_{\sigma}(x_{t-1}|x_t, \mu_{\theta}^*) \triangleq N \left( \sqrt{\alpha_{t-1}} \mu_{\theta}^* + \sqrt{1-\alpha_{t-1}-\sigma_t^2} \cdot \frac{x_t - \sqrt{\alpha_t} \mu_{\theta}^*}{\sqrt{1-\alpha_t}}, \sigma_t^2 I \right)
$$

putting all the above together, sampling from $P_{\theta}(x_{t-1}|x_t)$ is as follows:

$z \sim N(0, I)$

**Boxed:**
$$
x_{t-1} = \sqrt{\alpha_{t-1}} \left[ \frac{x_t - \sqrt{1-\alpha_t} \cdot \hat{\epsilon}_{\theta}^*}{\sqrt{\alpha_t}} \right] + \sqrt{1-\alpha_{t-1}-\sigma_t^2} \cdot \hat{\epsilon}_{\theta}^* + \sigma_t \cdot z
$$
