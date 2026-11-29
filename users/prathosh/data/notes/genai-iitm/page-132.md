---
title: "Deep Generative Models (GenAI, IITM) class notes — page 132"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 132
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\nabla_\theta J(\theta) = \int_\tau p_\theta(\tau) \sum_{t=0}^\infty \nabla_\theta \log \pi_\theta(a_t|s_t) R(\tau) d\tau
$$

**Boxed:**
$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim p_\theta} \left[ \sum_{t=0}^\infty \nabla_\theta \log \pi_\theta(a_t|s_t) R(\tau) \right]
$$

$$
\theta^{t+1} \leftarrow \theta^t + \alpha \nabla_\theta J(\theta)
$$

Define
$$
R_t \triangleq \sum_{k=0}^\infty \gamma^k r(s_{t+k}, a_{t+k})
$$

$$
R(\tau) = R_0
$$

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim p_\theta} \left[ \sum_{t=0}^\infty \nabla_\theta \log \pi_\theta(a_t|s_t) R_t \right]
$$

To reduce the variance of the above gradient estimator, a baseline function $b(s_t)$ is subtracted from the return.

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim p_\theta} \left[ \sum_{t=0}^\infty \nabla_\theta \log \pi_\theta(a_t|s_t) [R_t - b(s_t)] \right]
$$

$$
b(s_t) = V^\pi(s_t) : \text{value function.}
$$
