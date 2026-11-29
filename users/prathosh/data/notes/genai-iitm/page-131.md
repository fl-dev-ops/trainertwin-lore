---
title: "Deep Generative Models (GenAI, IITM) class notes — page 131"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 131
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**The policy Gradient Theorem**

We need to obtain the gradient of the following objective function:
$$J(\theta) = \mathbb{E}_{\tau \sim p_\theta} [R(\tau)]$$

$$\nabla_\theta J(\theta) = \nabla_\theta \int_\tau p_\theta(\tau) R(\tau) d\tau$$
$$= \int_\tau \nabla_\theta [p_\theta(\tau) \cdot R(\tau)] d\tau$$

$$\nabla_\theta p_\theta(\tau) = p_\theta(\tau) \cdot \nabla_\theta \log p_\theta(\tau) : \text{log grad trick}$$

$$\therefore \nabla_\theta J(\theta) = \int_\tau p_\theta(\tau) \nabla_\theta \log p_\theta(\tau) \cdot R(\tau) d\tau$$

consider $\nabla_\theta \log p_\theta(\tau)$

we have $$p_\theta(\tau) = \rho(s_0) \prod_{t=0}^\infty \pi_\theta(a_t|s_t) p(s_{t+1}|s_t, a_t)$$

$$\therefore \nabla_\theta \log p_\theta(\tau) = \sum_{t=0}^\infty \nabla_\theta \log \pi_\theta(a_t|s_t)$$
