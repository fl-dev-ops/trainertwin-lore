---
title: "Deep Generative Models (GenAI, IITM) class notes — page 130"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 130
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Trajectory distribution under the policy $\pi_\theta$:
$$P_\theta(\tau) = \rho(s_0) \prod_{t=0}^{\infty} \pi_\theta(a_t|s_t) p(s_{t+1}|s_t, a_t)$$

**Goal of RL**: Learn a "good" policy, given trajectories coming from it.

Discounted Return for a trajectory $\tau$:
$$R(\tau) = \sum_{t=0}^{\infty} \gamma^t r(s_t, a_t)$$

objective is to maximize the expected return under $\pi_\theta$.

$$J(\theta) = \underset{\tau \sim P_\theta}{\mathbb{E}} R(\tau) = \int P_\theta(\tau) R(\tau) d\tau$$

**Boxed:** $\pi_\theta^* = \underset{\theta}{\text{argmax}} J(\theta)$

$\theta^{t+1} \leftarrow \theta^t + \alpha \nabla_\theta J(\theta)$ : policy updating using grad descent.
