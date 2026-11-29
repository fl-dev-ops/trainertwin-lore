---
title: "Deep Generative Models (GenAI, IITM) class notes — page 6"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 6
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

solve the following optimation problem:

$$
\theta^* = \underset{\theta}{\operatorname{argmin}} D(p_x || p_\theta)
$$

upon solving the above optimization problem, the distribution $p_x$ is implicitly estimated by $g_\theta(z)$ & one can sample from $p_x$ using $g_\theta(z)$

[Diagram: A block diagram showing an input $z \sim N(0,I)$ passing through a block $g_{\theta^*}(z)$ to produce an output $\hat{x} \sim p_{\theta^*}(\hat{x})$, which is noted as being (close to $p_x$).]

**Inference**

a sample from $z \sim N(0,I)$, passed through $g_{\theta^*}(z)$ would produce a sample from $p_{\theta^*}(\hat{x})$ which is close to $p_x$, we end up sampling from $p_x$.
