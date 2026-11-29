---
title: "Deep Generative Models (GenAI, IITM) class notes — page 107"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 107
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

that generates a given $x_0$, from the reverse diffusion process.

The above issues (slow-sampling & non-unique invertibility) of DDPMs are solved with DDIMs.

**DDIMs**:
Let us consider a family of inference distributions, parameterized by a vector $\sigma \in \mathbb{R}_{\ge 0}$

$$q_{\sigma}(x_{1:T}|x_0) \triangleq q_{\sigma}(x_T|x_0) \prod_{t=2}^T q_{\sigma}(x_{t-1}|x_t, x_0)$$

where $q_{\sigma}(x_T|x_0) \triangleq N(\sqrt{\alpha_T}x_0, (1-\alpha_T)I)$ &

for all $t>1$
$$q_{\sigma}(x_{t-1}|x_t, x_0) \triangleq N\left(\sqrt{\alpha_{t-1}}x_0 + \sqrt{1-\alpha_{t-1}-\sigma_t^2} \cdot \frac{x_t - \sqrt{\alpha_t}x_0}{\sqrt{1-\alpha_t}}, \sigma_t^2 I\right)$$

The forward process corrs. to the above posterior is:
$$q_{\sigma}(x_t|x_{t-1}, x_0) = \frac{q_{\sigma}(x_{t-1}|x_t, x_0) q_{\sigma}(x_t|x_0)}{q_{\sigma}(x_{t-1}|x_0)} \quad \text{Baye's rule.}$$
